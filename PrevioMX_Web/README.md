# PrevioMX Web

SPA React 18 + Vite 5. Consume la API .NET (`PrevioMX_Api`).

## Rutas (`basename="/PrevioMX"`)

| Ruta | Vista | Guard |
|---|---|---|
| `/` | `LoginView` | pública; si hay sesión → `/dashboard` |
| `/login` | redirect a `/` | — |
| `/dashboard` | Pendientes del equipo | JWT / `VITE_DEV_MODE` |
| `/capture/:reference` | Captura de partidas | JWT / `VITE_DEV_MODE` |
| `*` | redirect a `/dashboard` | **sin** `ProtectedRoute`; si no hay sesión, `/dashboard` redirige a `/` |

URL de desarrollo: `http://localhost:5173/PrevioMX/` (no el puerto 3000).

`LoginForm.jsx` (`type="email"`) **no se importa**. El login real es `LoginView.jsx`.

## Setup

```bash
npm install
npm run dev
```

`.env.development`:

```
VITE_API_BASE_URL=https://localhost:5001
VITE_DEV_MODE=false
```

`.env.production` (build): `https://preproduccion.grupoei.com.mx/PrevioMXApi`.

Sin `VITE_API_BASE_URL`: dev → `https://localhost:5001`; prod → `http://192.168.6.185/PrevioMX/Api`.

`VITE_AB3_URL` está en `.env*` y **no se referencia** en `src/`.

`API_CONFIG.RETRY_ATTEMPTS` / `RETRY_DELAY` tampoco se usan.

`main.jsx` monta la app en `React.StrictMode`. En desarrollo React repite los efectos: el dashboard vuelve a llamar `getPendientes` y la captura vuelve a pedir detalle, catálogos y proveedor. No es el retry de Axios. El build de producción no lo hace.

`.gitignore` nombra `PrevioMX_Web/package-lock.json`, pero el archivo ya está en el índice, así que Git sigue versionándolo. `npm install` debe respetar ese lockfile.

## Auth

1. `LoginView` envía el campo “Usuario / Correo” (`type="text"`, `name="email"`) a `POST /api/Auth/login` como `{ usuario, password }`.
2. Guarda `token` y `user` en `localStorage`. Descarta `refreshToken`. El guard usa `isAuthenticated === !!user` (un token sin objeto `user` no cuenta). `authService.isAuthenticated()` devuelve `!!token` y no se llama. `user.lider` no se consulta.
3. Interceptor de request: si el cliente considera el JWT vencido, limpia sesión **antes** de llamar. El decode es `atob` del payload **sin** pasar de base64url a base64 (`api.service.js` y `AuthProvider.jsx`). Un `-` o `_` en el segmento cuenta como vencido aunque `exp` siga vigente. Ese rechazo también bloquea el primer `POST /api/Auth/login` si quedó un token viejo.
4. 401/403 Axios → logout y redirect a `/PrevioMX/`, **excepto** `POST /api/Protected/valida-token-teamleader`. El 401 de credenciales **no** está exceptuado: borra también `captureData`. La recarga solo ocurre si `pathname` no es exactamente `BASE_URL` (`/PrevioMX/`).
5. Timeout/red (`ECONNABORTED`, `ERR_NETWORK`) también limpian sesión si el JWT no existe o ya venció.
6. `register` / `refresh` existen en `auth.service.js` pero la API no los implementa. `refreshToken()` además POST-ea **sin body**.

`VITE_DEV_MODE=true` crea un usuario mock (`id: dev-user`) en React **sin JWT y sin `localStorage.user`**. Sirve para pintar rutas; `getPendientes` usa equipo vacío.

Cierres de sesión (efectos distintos):

| Origen | Qué borra |
|---|---|
| `Header` (botón) | `localStorage.clear()` |
| Interceptor Axios | `token`, `user`, `captureData` |
| `authService.logout()` | `token`, `user` |

Flujo de captura, MMS, OpenPO, cierre y reapertura: [docs/FLUJO_CAPTURA.md](docs/FLUJO_CAPTURA.md). Runbook de síntomas: [../PrevioMX_Api/HelpFiles/RUNBOOK.md](../PrevioMX_Api/HelpFiles/RUNBOOK.md).

## Servicios

| Archivo | Rol |
|---|---|
| `src/config/api.config.js` | `BASE_URL`, timeout 30s |
| `src/services/api.service.js` | Axios + interceptores |
| `src/services/auth.service.js` | login / storage |
| `src/services/previo.service.js` | catálogos, visualización, clasificación, TL |

`getClasificacion()` llama un GET que **no existe**. El formulario usa `validarPost()`.

No hay cliente para `validar-cuarentenas`.

El dashboard **no** usa `AuthContext` para listar: lee `localStorage.user.equipo`.

## Vite / PDF / IIS

- `base: '/PrevioMX/'`.
- Plugin `copyPdfWorker` copia `pdf.worker.min.mjs` a `dist/` (producción / IIS).
- En dev, PDF.js carga el worker desde `node_modules`.
- Proxy `/api` → `process.env.VITE_API_BASE_URL || http://localhost:5001`. Axios **no** usa ese proxy (URL absoluta). `loadEnv` no se llama.

El visor pide PDFs vía `pdfjsLib.getDocument`:

- Same-origin → URL directa.
- Cross-origin → `GET {BASE_URL}/api/Visualization/pdf-proxy?url=` con header JWT propio (no Axios).

Hosts del proxy: grupoei, aduax, `*.amazonaws.com`, y solo si la URL del query es HTTPS. El visor manda al proxy cualquier otro origen, incluido `http://`. Esa URL se lista (el API acepta el esquema al partir `ruta_documento`) y el proxy responde 400. Un 403 de pdf.js **no** dispara el interceptor. La etiqueta del combo es el nombre del path; el query se conserva en `rutaDocumento`.

“Abrir en nueva pestaña” no usa ese proxy: abre `rutaDocumento` tal cual. “Ver expediente” es una URL fija de `web.aduax.com/Arrivedexp/referencias.aspx` (`id` = referencia, `r=0`). `VITE_AB3_URL` no entra en ese botón.

El zoom arranca en 150 %. Rotación y número de página se comparten entre documentos de la misma captura; un PDF más corto puede dejar el visor en error de `getPage` sin paginador.

`public/web.config` (IIS):

- MIME `.mjs` → `application/javascript` (sin esto el worker PDF falla).
- Rewrite SPA: si no es archivo/carpeta → `index.html`.

## Build

```bash
npm run build
npm run preview
```

El artefacto espera hospedarse bajo `/PrevioMX/`. `pdf.worker.min.mjs` debe quedar en la raíz del publish junto al `index.html`.

## Trampas

- CORS de la API solo acepta localhost. Front en otro origen + API local = error de navegador.
- Certificado `https://localhost:5001`: el navegador debe confiarlo o las llamadas fallan.
- Catálogo proveedores: la UI pagina desde `0`; el API default y `More` asumen 1-based. Con una sola página `More` sigue en true y el scroll concatena la página siguiente. El cuadro vacío no lista todo: reaplica el id de proveedor (`initialFilter`).
- Dos llamadas iguales al abrir dashboard o captura en `npm run dev`: `StrictMode`, no un bug de retry.
- OpenPO: enviar `packing` aunque el form no lo valide.
- `api.service.js` trata casi cualquier 403 Axios como sesión expirada.
- Multibulto: un `POST registrar-partida` por bulto seleccionado; un fallo parcial no revierte los éxitos.
- Login 401: `LoginView` no ve `err.status` (el service lanza `response.data`).
- Reabrir previo: la UI no exige contraseña, pero la API responde 400 si `password` va vacío. Sin fila en `sp_previo_TL` el resultado es 500, no `puedeRegenerar: false`.
- Cantidad fuera de `spCantidades` (comas) pide el mismo token de Team Leader que UM/país. El `usuario` de ese POST es `user.usuario`, no `idUsuario`. El campo solo acepta hasta 4 dígitos; cancelar un conflicto OpenPO deja el Standard Pack, no el PO.
- Bodega y tipo de envío se ven en el dashboard y no entran al filtro de búsqueda. La fecha se ordena como texto.
- En edición, el icono `clasificado` y el form pueden no coincidir hasta revalidar el número de parte. Detalle en [docs/FLUJO_CAPTURA.md](docs/FLUJO_CAPTURA.md).
- El lápiz de proveedor se apaga cuando la lista ya tiene partidas. El OCR de número de parte es el único OCR que corre; el modal de “texto extraído” no se alcanza.
- El form de partida no aparece hasta elegir un bulto que ya exista en el detalle. Corregir el número de parte borra series y tokens de Standard Pack. `spMms` no se muestra. En OpenPO, un `validar-post` vacío al elegir producto deja la UM/país del PO como si fueran Standard Pack.
- El filtro de cliente del dashboard arranca con todos los clientes, pero con más de tres el botón dice `+N opciones seleccionadas`. Desmarcar todos vacía los checks y la tabla vuelve a mostrar todas las filas.
- `src/utils/helpers.js` no se importa. `formatDate` usa `es-MX` y mes largo. La tabla de pendientes formatea en `DashboardView` con `es-ES`, día de dos dígitos y mes corto. Usar el helper cambiaría el texto y el orden lexicográfico.
