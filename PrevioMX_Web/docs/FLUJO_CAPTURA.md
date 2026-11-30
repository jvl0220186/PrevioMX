# Flujo de captura

Codepaths: `DashboardView.jsx`, `DashboardTable.jsx`, `CaptureView.jsx`, `AddPartidasForm.jsx`, `ProveedoresCombo.jsx`, `PdfOcrViewer.jsx`, `previo.service.js`.

## Dashboard → captura

1. Al montar, lee `localStorage.user.equipo` (no `AuthContext`) y llama `getPendientes(equipo)` (`GET /api/Visualization/pendientes/{equipo}`). Sin `user` (p. ej. `VITE_DEV_MODE`) el equipo es `''`.
2. KPIs por `estatus` **exacto**: `Sin Documentos`, `Procesando Documentos`, `Documento Listo`. Click en un KPI filtra la tabla.
3. El chip del Header “Pendientes” es `total - Documento Listo` (incluye “Procesando…”).
4. Filtro extra: multi-select de cliente y búsqueda (referencia, cliente, proveedor, fecha, bultos, estatus). `CustomDropdown` se monta **sin** `initialSelection`; su estado inicial es la lista `options` (todos los clientes) porque el control no se pinta hasta que termina la carga. Con más de 3 clientes el botón no lista los nombres: dice `+N opciones seleccionadas`. Desmarcar **todos** deja el arreglo vacío; `applyFilters` solo filtra si `clients.length > 0`, así que la tabla vuelve a mostrar todos los clientes aunque los checks queden vacíos. El dropdown no tiene un efecto que vuelva a copiar `options` si la lista cambia después.
5. Columnas visibles extra: **Bodega** y **Tipo Envío**. La búsqueda no las incluye (tampoco `idCliente`). Celdas de texto de más de 50 caracteres se cortan; el valor completo queda en el atributo `title`.
6. El orden de columnas es en el cliente (`a[key] < b[key]`, sensible a mayúsculas). `bundles` es número. `date` ya viene de `toLocaleDateString('es-ES')`, así que el orden es lexicográfico, no por calendario.
7. Columna IA: el map fuerza `ai: false`; siempre muestra “—”.
8. “Iniciar Captura” guarda `captureData` y navega a `/capture/:reference`. Si `status` es “Sin Documentos” (case-insensitive) primero pide confirmación (“Mercancía Sin Documentos”).

`CSP_PMX_ObtenerPendientes` también devuelve `idBodega`, `fechaPrevio`, `tipoCaptura`, `fechaDocumento` y `esOpenpo`. El map del dashboard no los usa. El flag OpenPO de la captura sale del **primer** ítem de `detalle-entrada` (`EsOpenPO`), no de `esOpenpo` de la lista.

Si `equipo` va vacío (`VITE_DEV_MODE`), la URL queda `/api/Visualization/pendientes/` y **no** coincide con `pendientes/{equipo}` (404). El 400 `"Equipo es requerido"` solo corre cuando el segmento llega y es blanco. La vista ignora el body y muestra siempre `"Error al cargar los datos."`.

`captureData` (localStorage):

```json
{
  "reference": "…",
  "idCliente": "",
  "client": "",
  "idProveedor": "",
  "provider": "",
  "date": "",
  "bundles": 0,
  "status": "",
  "documentos": [{ "documento": "archivo.pdf", "rutaDocumento": "https://…" }]
}
```

`CaptureView` solo reutiliza `captureData` si `data.reference === :reference`. Si no coincide, ignora storage. Hay fallback legacy `rutaDocumento` → un solo documento.

`GET detalle-entrada` responde `{ items }` y nada más. El código lee `detalle.fechaEntrada`, `detalle.idCliente`, `detalle.cliente`, `detalle.idProveedor` y `detalle.proveedor`, pero esas propiedades no existen en el DTO: un deep link o un `captureData` de otra referencia deja cliente y fecha en blanco **después** del 200. La lista de PDF se arma una sola vez desde `captureData` (`documentos` o el fallback) y no se vuelve a pedir. Sin storage coincidente no hay visor, aunque la entrada tenga `ruta_documento` en pendientes.

### Reabrir previo

Se muestra solo si hay término de búsqueda, la tabla filtrada queda vacía **y** `GET existe-previo-cerrado/{término}` responde `estatus: true` (debounce 400 ms). Un filtro de KPI/cliente que vacíe la tabla **sin** término no dispara el check.

1. Modal: “credenciales especiales” (no el JWT de sesión). El botón Validar solo exige `usuario` no vacío. La contraseña **no** es obligatoria en la UI.
2. El modal se cierra **antes** del request. Un fallo solo deja toast.
3. `POST /api/Visualization/puede-reabrir-previo`. Si `password` va vacío o en blanco, la API responde **400** `{ "message": "Contraseña es requerida" }` y no ejecuta `sp_previo_TL`.
4. Si `puedeRegenerar === true` → `GET /api/Visualization/reabre-previo/{referencia}`.
5. El ítem reabierto se guarda en `captureData` y se navega a `/capture/${searchTerm}` (**el término de búsqueda**, no `item.idEntrada`). La fecha se formatea con `toLocaleDateString('es-ES')`, igual que el dashboard.

Si `sp_previo_TL` devuelve fila, `puedeRegenerar` se hardcodea a `true`. Si no hay fila, `PuedeReabrirPrevio` retorna `null` y el controller responde **500** `{ "message": "No se obtuvo respuesta del procedimiento" }`. El toast “No se puede reabrir el previo con las credenciales proporcionadas” solo corre en un 200 con `puedeRegenerar !== true`; con el mapeo actual ese 200 no ocurre.

## Carga de captura

- Catálogos: `GET /api/Catalogos/1` (UM) y `/api/Catalogos/2` (países). Labels: `` `[${cValue}] ${cText}` ``. El dropdown guarda y envía `cValue` (`um` / `paisOrigen`), no el texto visible. OpenPO precarga `product.um` / `product.paisOrigen` tal cual vienen de `detalle-pos`.
- Detalle: `GET /api/Visualization/detalle-entrada/{id}`.
- Si el **primer** ítem tiene `esOpenPO === true` → `GET /api/Visualization/detalle-pos/{id}`.
- Proveedor: `GET /api/Visualization/proveedor-previo/{referencia}` pisa id y nombre si `idProveedor` no vacío. Si ese GET falla, se queda el valor de `captureData` (el detalle no trae proveedor). El lápiz “Cambiar proveedor” está **deshabilitado** cuando ya hay líneas con `idProducto` (`partidasCapturadas.length > 0`). El `title` del botón lo dice. Hay que cambiarlo antes de la primera partida; borrar todas las líneas vuelve a habilitarlo. El modal solo escribe estado React: `idProveedor = cValue`, `provider = cText` crudo (sin el prefijo `[cValue]` de UM/país). Aceptar sin haber elegido cierra el modal y no cambia nada. No hay endpoint de “guardar proveedor”: el id nuevo viaja en el siguiente `registrar-partida` / `actualizar-partida`. Recargar la captura vuelve a llamar `proveedor-previo` y pisa la selección. El combo abre filtrando por el id actual (`initialFilter`) y pagina desde `0`. Si el cuadro de búsqueda queda vacío, el filtro vuelve a ser ese id: no aparece el catálogo completo. Hay que escribir un texto no vacío. `More` se calcula 1-based (`page < totalPages`); con página `0` y una sola página permanece `true`, y el scroll pide `page + 1` y concatena lo que responda el SP.

Si `detalle-entrada` o un catálogo fallan y `captureData.reference` coincide, **no** hay pantalla de error: quedan el header y los PDF del storage, con partidas y catálogos vacíos. `refreshPartidas()` (tras guardar o borrar) traga el error (`console.error` solamente). El toast de éxito de la partida igual se muestra y la lista puede quedar vieja.

KPIs locales (sobre `detalle.items`):

| KPI | Fórmula |
|---|---|
| Total bultos | `distinct idBulto` |
| Capturados | `distinct idBulto` con `idProducto` no vacío |
| Pendientes | total − capturados |
| Líneas | items con `idProducto` no vacío |

La lista agrupa por `idBulto` (sin id → grupo `Sin Bulto`). En cada fila:

| Señal | Origen | Efecto |
|---|---|---|
| Icono check / reloj | bool `clasificado` | Solo visual. El form no lo usa. |
| Badge de advertencia | bool `discrepancia` de la línea | Solo visual. El checkbox del cierre arranca en `false` y no copia este valor. |
| Badge `MMS` | string `mms` no vacío | El bool `series` del DTO no se lee. |
| Descripción | `descripcionClas` | Se corta a 40 caracteres. |
| Comentarios | `comentarios` | Se cortan a 20; el texto completo queda en `title`. |

Cero partidas con `idProducto` muestra el texto “Este documento no fue procesado con IA”. No hay flag de IA: el dashboard fuerza `ai: false` y este empty state es solo “lista vacía”.

## Partidas (Standard Pack / MMS)

Al salir del número de parte (blur o Enter) y al aplicar OCR: `POST /api/Clasificacion/validar-post` `{ idEntrada, idProducto }` vía `validatePartNumber`. Elegir un producto del dropdown OpenPO usa otro camino, `validatePartNumberForOpenPO` (mismo POST).

`getSpFromResult` acepta camelCase o PascalCase. `spCantidades` sale de `spCantidades` en el JSON, no del nombre de columna `sp_cantidades`.

La respuesta cuenta como **vacía** solo si faltan a la vez `clasificacion`, `descripcion` y los flags `isSpum` / `isSppo` / `isSpmms`. `isRrmms`, `spCantidades` y el texto `spMms` no evitan ese caso: si el SP manda únicamente esos campos, el form los tira.

| Camino | 200 vacío | 404 u otro error | Hay datos y `clasificacion` no son 10 dígitos |
|---|---|---|---|
| Normal (`validatePartNumber`), también OpenPO manual y OCR | Borra descripción, clasificación, UM, subcantidad y país. `resetSpInfo()`. Toast de fotografías. | Mismo toast y `resetSpInfo()`. No borra lo ya escrito en el form. | Deja la descripción que vino del API. Fuera de edición, pisa UM y país con el SP. Si hay algún flag SP y falta `spUm` o `spPo`, ese campo queda `''`. |
| Producto elegido del PO (`validatePartNumberForOpenPO`) | No borra cantidad, UM ni país del PO. Inventa Standard Pack: `isSpum` / `isSppo` quedan en true si el PO trae valor, y `spUm` / `spPo` copian ese valor. `isSpmms`, `isRrmms` y `spCantidades` quedan vacíos. Toast: “Se usarán los valores del OpenPO”. | Mismos flags inventados, sin toast. | Toast más corto (“requerirá fotografías”). El modal de conflicto de UM/país puede abrirse antes. |

Producto **clasificado** solo si `clasificacion` cumple `/^\d{10}$/`. El toast de fotografías no abre carga de imágenes: la UI no tiene ese flujo. El efecto al guardar es descripción opcional y, si va vacía, `comentarios` empieza con el literal `REVISION` (más `[NP Físico: …]` y las notas, unidos por espacio).

`spMms` se copia al estado y no se renderiza. El aviso en pantalla es el texto fijo “requiere MMS” o “MMS opcional”.

El `onChange` del número de parte (cuando el input no está disabled) pone `isProductoClasificado` en false y llama `resetSpInfo()` antes del blur: se pierden las series ya capturadas y las autorizaciones de token de UM, país y cantidad. El efecto de OCR hace lo mismo al aplicar el texto. En OpenPO, si hay POs y no está el modo manual, el input queda `disabled` en cuanto ya hay número de parte. El lápiz junto al producto activa el modo manual, borra número de parte y descripción (deja cantidad, UM y país) y también llama `resetSpInfo()`. “Volver a lista” limpia además cantidad, UM, subcantidad y país.

`spCantidades` se parte por comas (cada ítem se recorta). Al salir de cantidad, si hay sugerencias y el número (`parseFloat`) no coincide con ninguna, el form pide token de Team Leader. Cancelar deja la **primera** sugerencia. El valor que había al hacer focus (`cantidadPrev`) solo se restaura si esa lista quedó vacía mientras el modal estaba abierto.

| Flag | Efecto en UI |
|---|---|
| `isSpum` + `spUm` | Prefill / alerta si la UM difiere. Cambiar UM pide token de Team Leader. |
| `isSppo` + `spPo` | Igual para país de origen. |
| `spCantidades` | Cantidad fuera de la lista (coma-separada) pide token de TL. |
| `isSpmms` | Badges/alertas MMS (opcional). |
| `isRrmms` | MMS **obligatorio**: número de series === cantidad. |

## Editar una partida

Click en la fila abre el form. El botón de borrar hace `stopPropagation`. El icono de la fila usa el bool `clasificado` de `detalle-entrada` (check / reloj). Ese DTO no trae el string `clasificacion`.

Al abrir, `isProductoClasificado` queda en false hasta blur o Enter del número de parte (`validar-post`). Hasta entonces la descripción es opcional, no se validan marca/modelo, y los flags de Standard Pack están vacíos. Si el MMS guardado tiene series, el form fuerza `isSpmms` antes de revalidar. Grupos MMS sin serie se descartan al parsear (`marca|modelo|serie`).

Al revalidar en edición, UM y país no se pisan con el Standard Pack. Los valores actuales de UM, país y cantidad se marcan como ya autorizados. El bulto queda bloqueado; no hay multibulto en edición.

El parser de notas solo extrae `[NP Físico: …]`. Un `REVISION` previo se queda en el textarea. Si la descripción sigue vacía, `buildComentarios()` antepone otro `REVISION`.

Bajo la cantidad, `numeroALetras` muestra el entero en español (`parseInt`; los decimales se truncan). Es ayuda visual: el payload manda `String(quantity)`. Número de parte, descripción, NP físico y serie se fuerzan a mayúsculas al teclear.

Al pie de la lista, un total por UM suma `parseFloat` de `cantidad` (cada coma pasa a punto). UM vacía se agrupa como `Sin UM`.

Los inputs Marca / Modelo / Serie se renderizan siempre. La obligatoriedad la define solo `isRrmms`.

La serie se fuerza a mayúsculas. No se puede agregar serie si marca/modelo están en invalidación. Duplicados de serie se rechazan case-insensitive. Tope: no más series que la cantidad.

Payload MMS:

```
marca|modelo|serie~marca2|modelo2|serie2
```

Marca y modelo se validan al blur contra `POST /api/Visualization/validar-marca` y `validar-modelo` cuando el producto está clasificado. `valido: false` deja el campo en rojo y no permite agregar la serie. Un 404 (`"No se pudo validar la marca"` / `"No se pudo validar el modelo"`), un 500 o un fallo de red entran al `catch` y el form **deja el campo como válido**. Los DTO no tienen `[Required]`: un body con strings vacíos igual llama al SP.

## Alta y bulto

En alta, el bulto se **bloquea** al elegirlo (`isBultoLocked`): desaparece el checkbox Multibulto y el combo queda disabled. Hasta ese lock el form solo muestra el selector de bulto. PO, número de parte, cantidad, MMS, notas y los botones de guardar no se renderizan. Las opciones salen de los `idBulto` distintos de `detalle-entrada` (también filas sin producto). No hay captura libre de un bulto que el SP no devolvió: lista vacía = no se puede abrir el resto del form. En edición el lock arranca en true.

El botón de repetir llama `unlockBulto()`: limpia el bulto, apaga multibulto y pone en 0 el contador local. Ese contador (`partidasCount`, texto “N partidas agregadas a este bulto”) no es el total del servidor; se reinicia al desbloquear.

El botón dice “Guardar y Agregar Otra”. Un alta con todos los bultos en `estatus: true`, o un alta parcial, **no cierra** el form: `resetFormForNewPartida()` conserva bulto, `selectedPO` y `ocCompra`, limpia el resto y llama `onPartidaSaved` → `refreshPartidas()`. El contador local suma solo los éxitos. Si **todos** fallan, el form no se resetea. La edición sí cierra el form a los 500 ms cuando `estatus` es true.

CRUD:

- Alta: `POST /api/Visualization/registrar-partida` — **un request por bulto** si el form está en multibulto (`selectedBultos`). Un fallo parcial no deshace los éxitos.
- Edición: `PUT /api/Visualization/actualizar-partida` (`id > 0`)
- Baja: `DELETE /api/Visualization/eliminar-partida` con **body JSON** (`id`, `idBulto`, `referencia`, `idProducto`). El controller no valida `id`; la UI manda `parseInt(id) || 0`. Un 200 con `estatus: false` deja la fila y el modal de confirmación abierto (solo se cierra si `estatus` es true). Mientras `deleting` es true, cerrar el modal no hace nada.

`usuario` en el payload de partida: `localStorage.user.idUsuario || usuario || "unknown"` (distinto del token de TL, que usa solo `usuario`). Si `um === "JGO"` el form exige `subCantidad` y la envía; si no, `""`. `DetalleEntradaDto` no tiene `sub_cantidad`: al editar el campo arranca vacío y, con UM `JGO`, el botón sigue deshabilitado hasta volver a capturarla. El SP de actualizar sí recibe `@sub_cantidad`. En OpenPO, `ocCompra` cae a `selectedPO` si el campo está vacío. `comentarios` lo arma `buildComentarios()` (puede incluir `REVISION`).

## Token de Team Leader

Si el capturista desvía UM, país o cantidad del Standard Pack (o elige OpenPO en un conflicto), `AddPartidasForm` pide un token y llama `POST /api/Protected/valida-token-teamleader`.

El input es `type="password"`. `onChange` se queda solo con dígitos y corta en 4 (`replace(/\D/g, '').slice(0, 4)`). El botón Validar **no** se deshabilita por longitud. Vacío o solo espacios: toast “Ingrese el token para continuar” y **no hay POST**. Uno a cuatro dígitos se envían como string. `ValidarTokenTeamleaderRequest` no tiene `[Required]`, ni largo, ni “solo dígitos”: otro cliente puede mandar cualquier texto.

`usuario` de ese POST es `localStorage.user.usuario` (o `"unknown"`). No usa `idUsuario`. `getUsuarioLogueado()` hace `JSON.parse` de `localStorage.user` sin `try`. Si el JSON está roto, el `catch` del modal muestra `error.message` y el modal sigue abierto. El campo `usuario` de registrar/actualizar partida sí es `idUsuario || usuario || "unknown"`.

El form solo aplica el cambio si la respuesta 2xx trae `correcto === true`. Cualquier otro 2xx deja el modal abierto y no toca UM, país ni cantidad. 401 y 404 caen al `catch` y tampoco cierran el modal.

- **200** solo si el SP devuelve fila y `Correcto == true`. El body incluye `usuarioAprobo`; el toast lo muestra entre paréntesis. Ese toast reemplaza el de “Se usaron los valores del OpenPO” cuando el token venía de un conflicto.
- **401** si hay fila y `Correcto` no es true: `{ correcto, mensaje }` (sin `usuarioAprobo`). Cae al `catch`. Este 401 **no** cierra la sesión.
- **404** `{ "message": "No se pudo validar el token" }` si el SP no devuelve fila. También cae al `catch` (`message`, no `mensaje`).
- El DTO no tiene `[Required]`. Un body `{}` igual llama al SP con strings vacíos. El form no manda ese body: el vacío se queda en el cliente.
- `user.lider` y el claim `Lider` no intervienen. El flag de login no autoriza el desvío.

`SingleSelectDropdown` pinta la opción al hacer click, **antes** de que el padre la acepte. Si UM o país piden token, `formData` no cambia hasta `correcto === true`. El combo puede mostrar el valor rechazado. Cancelar sube `unitDropdownVersion` o `countryDropdownVersion` y remonta el combo (la `key` queda `unit-N` o `country-N`), así el label vuelve a `getLabel` del valor que sigue en el form.

| Cancelar desde | Efecto |
|---|---|
| Cantidad | Deja la primera sugerencia ya recortada. `cantidadPrev` (valor al `onFocus`) solo si `parseSpCantidades()` quedó vacío. |
| UM | Si `isSpum && spUm`, **pisa** la UM con `spUm`, también una desviación que ya tenía token. Si no, restaura `prevValue` (la UM del form al abrir el modal). |
| País | Igual, con `spPo`. |
| Conflicto OpenPO | No aborta. Llama `resolveConflict(false)`: aplica el Standard Pack y muestra el toast de éxito. El modal de conflicto no vuelve a abrirse. |

## OpenPO

- Selectores de PO / producto desde `detalle-pos`. Solo aparecen con el bulto ya bloqueado.
- Productos ya usados llevan sufijo ` ✓`. “Usado” es el `idProducto` de las partidas cargadas o un `Set` de la sesión del form. Ese set solo crece cuando **todos** los `registrar-partida` del submit vuelven `estatus: true` y no era captura manual. Un alta parcial no lo marca; si `refreshPartidas` sí trae la línea, el ✓ sale de la lista. El label es `{idProducto} - {descripcion.slice(0, 30)}...` con los tres puntos siempre. El PO lleva ✓ si **cualquier** producto de ese PO está usado. Al elegir, el parser quita un ` ✓` final.
- Si `poOptions` queda vacío (el SP no trajo POs, o `getDetallePOs` falló y `CaptureView` deja `[]`), el alerta verde dice “Todos los productos del OpenPO han sido capturados” y el número de parte queda editable. No distingue fallo de “ya no hay productos”.
- Si el PO tiene un solo producto y tanto `idProducto` como `descripcion` son `REVISION` (trim, mayúsculas), no se muestra el selector: pasa a captura manual de número de parte.
- Alta de PO extra: `POST /api/Visualization/agregar-openpo`. El modal tiene `po` y `packing`; el cliente solo bloquea si falta `po`. Sin `packing` la API responde 400 (“Paking es requerido”).
- Conflicto OpenPO vs Standard Pack: solo UM y país, no la cantidad. Hay conflicto solo si el SP trae flag y valor **y** el PO trae otro valor distinto. El modal no tiene botón de cierre ni handler de clic fuera: solo “Usar OpenPO” y “Usar Standard Pack”. “Usar Standard Pack” no pide token. “Usar OpenPO” abre el token (el modal solo existe cuando ya hay esa diferencia). Cancelar ese token aplica el Standard Pack: no deja el PO ni reabre el conflicto. Si el token pasa, `spUm` / `spPo` se reemplazan por el valor del PO y el flag del SP se queda: el siguiente cambio se compara contra el PO, no contra el valor original del SP.
- Si no hay conflicto, la UM queda en `spUm` cuando `isSpum && spUm`; si no, en la UM del PO. El país igual. Además `isSpum` pasa a true si el SP lo trae **o** el PO trae UM (`isSpum || !!openPOUm`); `spUm` cae al valor del PO cuando el SP no trae uno. Un `validar-post` con clasificación y sin UM de Standard Pack igual deja la UM del PO como si fuera SP, y cambiarla pide token. No hace falta el caso “respuesta vacía” para eso. `openPOValues` se escribe al elegir el producto y **no se lee**: la comparación usa los argumentos de `validatePartNumberForOpenPO`.
- Una respuesta vacía no abre este modal: deja la UM/país del PO y, a partir de ahí, cambiarlas pide token porque los flags SP quedaron inventados. Al elegir el producto, UM y país ya muestran el valor del PO y `resetSpInfo()` limpia los flags. Si luego hay conflicto, el modal se abre con esa UM y ese país todavía del PO; descripción y clasificación ya vienen del `validar-post`. `spInfo` no se escribe hasta uno de los dos botones.
- Si no quedan POs, se habilita captura manual. El blur de ese número de parte usa el camino normal, no `validatePartNumberForOpenPO`.

## Cierre

1. Checkbox “He verificado los desgloses…” habilita el botón.
2. Modal: `discrepancia` y `aplicaNom144` (ambos default `false`).
3. El modal se cierra **antes** del GET. Un fallo solo deja toast.
4. `GET /api/Visualization/validar-cierre-previo/{id}/{discrepancia}/{aplicaNom144}` (`true`/`false` literal).
5. El `idUsuario` lo toma la API del JWT (`NameIdentifier`), no del body. Sin ese claim: **401** `"No se pudo obtener el ID del usuario del token JWT"`. Sin fila del SP: **404** `"No se encontró información de validación para la entrada especificada"`.
6. La UI usa `estatus` y `msg`. Ignora `bultosTotales` y `bultosPrevio`. `estatus: true` → toast y `navigate('/dashboard')` inmediato. `false` → toast con `msg`, permanece en captura.

`validar-cuarentenas` no se llama desde la UI.

## PDF / OCR

`PdfOcrViewer` (pdfjs-dist + tesseract.js):

- Zoom 0.5–3 (paso 0.25). El valor inicial es **1.5** (150 %), no 100 %.
- La rotación vive en `CaptureView` (`pdfRotation`) y se pasa a `getViewport`. No se reinicia al cambiar de documento. Girar a la izquierda guarda `(n - 90) % 360`, así que el estado puede ser negativo (`-90`, `-180`, `-270`). El botón de reset solo aparece si el valor es distinto de 0.
- El número de página (`pageNum`) tampoco vuelve a 1 al cambiar el `<select>` de documentos. Si el PDF nuevo tiene menos páginas, `getPage(pageNum)` lanza y `PdfOcrViewer` sustituye su toolbar (páginas, zoom, rotación) por el mensaje de error. El selector de documentos de `CaptureView` sigue visible, pero `pageNum` no baja: otro PDF corto vuelve a fallar hasta elegir uno que tenga al menos esa página.
- Tesseract usa el idioma `spa`. Una selección menor de 5×5 px se ignora.
- El único camino que dispara OCR es el botón de recorte del número de parte (`ocrTarget = 'partNumber'` → `forceSelectionMode`). Al soltar el mouse el visor llama `runOcr` solo. El texto se recorta, se pasa a mayúsculas, se limpia el Standard Pack y se habilita captura manual de OpenPO. No llama `validar-post` hasta blur o Enter. Si Tesseract falla, el callback recibe `''` y el número de parte no cambia. El botón está disabled mientras corre `validar-post`, y también en OpenPO cuando ya hay un producto elegido, hay POs y la captura manual está apagada.
- El modal “Texto extraído (OCR)” (solo lectura + `navigator.clipboard.writeText`) está cableado al `else` de `onTextExtracted`, cuando `ocrTarget` no es `'partNumber'`. `runOcr` solo corre con `forceSelectionMode`, y ese modo es exactamente `ocrTarget === 'partNumber'`. Con el cableado actual el modal no se abre.
- “Abrir en nueva pestaña” hace `window.open(rutaDocumento)`: la URL cruda del SP, **sin** `pdf-proxy` y **sin** JWT. El visor puede cargar y la pestaña no.
- “Ver expediente” abre siempre `https://web.aduax.com/Arrivedexp/referencias.aspx?id={reference}&r=0`. No lee `VITE_AB3_URL` (esa variable sigue sin usarse en `src/`).
- Same-origin: carga directa. Cross-origin: `pdf-proxy` + header JWT via pdf.js (no Axios). El criterio es el origen, no el esquema: un `http://` de otro host también entra al proxy. 403 de pdf.js **no** pasa por el interceptor.
- Hosts del proxy: HTTPS de grupoei / aduax / `*.amazonaws.com`. Un `http://` que sí se listó (el split de `ruta_documento` acepta cualquier URI absoluta) recibe **400** `"Solo se permiten URLs HTTPS válidas"`.
- La etiqueta del `<select>` es `documento` (`Path.GetFileName` del path, sin query) o `Documento N` si viene vacía. `pdfUrl` y “Abrir en nueva pestaña” usan `rutaDocumento` completo, query incluido. Un segmento que es solo espacios no tumba el listado; un espacio pegado a la URL sí, porque `new Uri` corre en el API antes de llegar aquí.

En producción el worker debe existir en `{base}pdf.worker.min.mjs` (lo copia el plugin de Vite al `dist/`). En IIS hace falta el MIME `.mjs` de `public/web.config`.
