# DEFENSA_OUTBOX.md — Guía técnica, visual y defensa anticipada

**Proyecto:** Reportes de campo (PWA Outbox)  
**Temas:** 5.1 IndexedDB · 5.2 Outbox · 5.3 Background Sync / postMessage / fallback  
**Fecha de elaboración:** 30 de noviembre de 2026  
**Código inspeccionado:** implementación actual en este workspace (no se modificó ningún archivo de producción)

### Inventario real del workspace (tras inspección)

| Elemento | Estado |
|---|---|
| `index.html`, `styles.css`, `app.js`, `db-helper.js`, `sw.js`, `manifest.json` | Presentes |
| `icons/icon-192.png`, `icons/icon-512.png` | Presentes |
| Remoto Git | `https://github.com/M4ltin12/pwa-outbox-practica.git` (rama `main`) |
| `README.md`, `AGENTS.md`, `.cursor/`, `docs/`, `.nojekyll` | **No presentes** en el árbol actual |
| URL GitHub Pages | No verificada en esta sesión; patrón típico: `https://m4ltin12.github.io/pwa-outbox-practica/` (confirmar en navegador) |

### Constantes reales del código

| Constante | Valor | Archivo |
|---|---|---|
| `DB_NAME` | `pwa-outbox-db` | `db-helper.js` L1 |
| `DB_VERSION` | `1` | `db-helper.js` L2 |
| `STORE_NAME` | `transacciones_pendientes` | `db-helper.js` L3 |
| `ENDPOINT_API` | `https://jsonplaceholder.typicode.com/posts` | `app.js` L1, `sw.js` L4 |
| `TAG_SYNC` | `sync-reportes` | `app.js` L2, `sw.js` L5 |
| `CACHE_STATIC_NAME` | `static-outbox-v3` | `sw.js` L3 |

### Cómo usar este documento

1. Lee el **concepto** del capítulo.  
2. Observa el **diagrama de secuencia**.  
3. Recorre la **tabla paso ↔ código**.  
4. Abre los archivos en Cursor y sigue el **recorrido físico**.  
5. Ensaya las **preguntas de defensa**.

---

## Índice

1. [Comprensión general de Outbox](#1-comprensión-general-de-outbox)
2. [Primera apertura de la aplicación](#2-primera-apertura-de-la-aplicación)
3. [IndexedDB desde cero](#3-indexeddb-desde-cero)
4. [Mini-wrapper db-helper.js](#4-mini-wrapper-db-helperjs)
5. [Apertura y creación de la base de datos](#5-apertura-y-creación-de-la-base-de-datos)
6. [CREATE: guardarRegistro()](#6-create-guardarregistro)
7. [READ: obtenerTodosLosRegistros()](#7-read-obtenertodoslosregistros)
8. [UPDATE: actualizarEstadoRegistro()](#8-update-actualizarestadoregistro)
9. [DELETE: eliminarRegistro() y purga](#9-delete-eliminarregistro-y-purga)
10. [Registro de un reporte y DOM](#10-registro-de-un-reporte-y-manipulación-del-dom)
11. [Envío ONLINE](#11-envío-online-éxito-a-la-primera)
12. [Envío OFFLINE](#12-envío-offline-creación-de-un-pendiente)
13. [Separación de errores HTTP e IndexedDB](#13-separación-de-errores-http-e-indexeddb)
14. [Renderizado de la cola Outbox](#14-renderizado-de-la-cola-outbox)
15. [Service Worker: contexto y ciclo de vida](#15-service-worker-contexto-y-ciclo-de-vida)
16. [importScripts e IndexedDB compartida](#16-importscripts-y-acceso-compartido-a-indexeddb)
17. [Registro de Background Sync](#17-registro-de-background-sync)
18. [Evento sync: quién recibe y ejecuta](#18-background-sync-quién-recibe-y-ejecuta-el-evento-sync)
19. [event.waitUntil() en profundidad](#19-eventwaituntil-en-profundidad)
20. [Motor de sincronización y Promise.all()](#20-motor-de-sincronización-y-promiseall)
21. [postMessage](#21-postmessage-comunicación-entre-service-worker-y-página)
22. [Sincronización con pestaña cerrada](#22-sincronización-con-la-pestaña-cerrada)
23. [Fallback sin SyncManager](#23-fallback-sin-syncmanager)
24. [Evitar envíos duplicados](#24-evitar-envíos-duplicados-y-condiciones-de-carrera)
25. [Conectividad online/offline](#25-conectividad-online-offline-y-navigatoronline)
26. [Cache Storage y offline](#26-cache-storage-y-funcionamiento-offline)
27. [Promesas, callbacks y asincronía](#27-promesas-callbacks-y-asincronía)
28. [Manifest, instalación y GitHub Pages](#28-manifest-instalación-y-github-pages)
29. [Demostraciones prácticas](#29-demostraciones-prácticas-reproducibles)
30. [Preguntas anticipadas (≥60)](#30-preguntas-anticipadas-del-profesor)
31. [Preguntas trampa e hipotéticos](#31-preguntas-trampa-y-modificaciones-hipotéticas)
32. [Inventario técnico](#32-inventario-técnico-del-proyecto)
33. [Mapa de llamadas](#33-mapa-de-llamadas-entre-funciones)
34. [Defensa oral de 5 minutos](#34-defensa-oral-de-cinco-minutos)
35. [Resumen visual de emergencia](#35-resumen-visual-de-emergencia)

---

# 1. Comprensión general de Outbox

## A. Concepto desde cero

**Qué problema resuelve.** En campo a veces no hay internet. Si el usuario escribe un reporte y el `POST` falla, no debe perderse. La app lo guarda en el dispositivo y lo reintenta después.

**Qué es una PWA.** Progressive Web App: web que puede instalarse, trabajar con Service Worker y, tras precargar el App Shell, usarse con poca o ninguna red.

**Offline-first (en esta práctica).** Prioriza no perder datos del usuario: intenta red; si falla, persiste localmente.

**Persistencia local.** Guardar datos en el dispositivo (aquí IndexedDB), no en el servidor.

**IndexedDB.** Base de datos del navegador para objetos JS, asíncrona, usable desde página y Service Worker.

**Cola de pendientes.** Lista de operaciones aún no confirmadas por HTTP (`estado: 'pendiente'`).

**Patrón Outbox (adaptación académica).** No es el Transactional Outbox empresarial (escritura de negocio + evento en la misma transacción SQL del servidor). Aquí: intento POST → si falla → registro local pendiente → reintento (SW o fallback).

**HTTP / POST.** Petición para crear recurso. Endpoint: JSONPlaceholder.

**JSONPlaceholder.** API de práctica que **simula** POST (suele devolver 201). **No** persiste reportes reales.

**Service Worker.** Script en segundo plano, sin DOM, dirigido por eventos.

**Background Sync.** El navegador agenda un trabajo (`sync-reportes`) y puede disparar `sync` en el SW cuando hay conectividad.

**postMessage.** Mensaje del SW a pestañas abiertas para que repinten.

**Fallback.** Si no hay SyncManager o `sync.register` falla, `app.js` reenvía en `online` / al abrir.

### Qué hace / qué no hace

| Hace | No hace |
|---|---|
| Guardar reportes localmente | Backend propio |
| Reintentar POST pendientes | Garantía exactly-once |
| App Shell offline (tras precache) | Primera visita offline sin caché previa |
| Distinguir pendiente / sincronizado | Persistencia remota real |

## B. Diagrama de arquitectura

```mermaid
flowchart TB
  subgraph Pagina["Contexto página"]
    U[Usuario]
    HTML[index.html]
    CSS[styles.css]
    APP[app.js]
    DBH1[db-helper.js vía script]
    U --> HTML
    HTML --> CSS
    HTML --> DBH1
    HTML --> APP
    APP --> DBH1
  end

  subgraph SWCtx["Contexto Service Worker"]
    SW[sw.js]
    DBH2[db-helper.js vía importScripts]
    SW --> DBH2
  end

  subgraph Shared["Recursos compartidos mismo origen"]
    IDB[(IndexedDB pwa-outbox-db)]
    CACHE[(Cache Storage static-outbox-v3)]
  end

  subgraph Ext["Externos"]
    NAV[Navegador / SyncManager]
    API[JSONPlaceholder]
    GH[GitHub Pages / localhost]
  end

  APP --> IDB
  DBH2 --> IDB
  SW --> CACHE
  APP -->|sync.register| NAV
  NAV -->|evento sync| SW
  APP -->|POST| API
  SW -->|POST| API
  SW -->|postMessage| APP
  GH --> HTML
```

**Importante:** página y SW son **contextos JS separados**. No comparten variables globales. Sí pueden compartir IndexedDB y Cache del mismo origen. Comparten **código** de `db-helper.js` (cargado dos veces), no la misma instancia en memoria.

## C. Tabla de responsabilidades

| Archivo / componente | Responsabilidad | No debe |
|---|---|---|
| `index.html` | DOM, IDs, scripts | Lógica de sync |
| `styles.css` | Presentación | Persistencia |
| `db-helper.js` | CRUD IndexedDB con promesas | DOM / fetch |
| `app.js` | UI, primer POST, sync.register, fallback, render | Competir con SW si Sync opera |
| `sw.js` | App Shell, sync, postMessage | Acceder a `window`/`document` |
| `manifest.json` | Metadatos instalación | Almacenar reportes |
| IndexedDB | Reportes | Archivos estáticos |
| Cache Storage | App Shell | Cola Outbox |
| SyncManager | Agendar `sync-reportes` | Contener el payload del reporte |
| JSONPlaceholder | Simular POST | Persistencia real |

---

# 2. Primera apertura de la aplicación

## A. Concepto

Al abrir la URL, el navegador descarga HTML/CSS/JS, construye el DOM, ejecuta scripts, registra el SW, lee IndexedDB y pinta la lista.

## B. Diagrama de secuencia

```mermaid
sequenceDiagram
  autonumber
  actor U as Usuario
  participant NAV as Navegador
  participant HTML as index.html
  participant CSS as styles.css
  participant DBH as db-helper.js
  participant APP as app.js
  participant MF as manifest.json
  participant SW as sw.js
  participant IDB as IndexedDB

  U->>NAV: Abre http://localhost:5500/
  NAV->>HTML: GET index.html
  HTML-->>NAV: documento
  NAV->>CSS: GET styles.css
  NAV->>MF: lee link rel=manifest
  NAV->>DBH: GET db-helper.js (script L61)
  Note over DBH: Declara funciones globales
  NAV->>APP: GET app.js (script L62)
  Note over APP: Captura DOM L5-12<br/>Declara funciones<br/>Registra listeners L403+
  APP->>APP: actualizarIndicadorRed() L449
  APP->>APP: inicializarEscuchaMensajesSW() L450
  APP->>NAV: register('./sw.js') L375-376
  NAV->>SW: descarga e instala
  APP->>IDB: renderizarColaOutbox → obtenerTodosLosRegistros
  IDB-->>APP: registros o []
  APP->>HTML: pinta #lista-outbox
  APP->>IDB: recuperarPendientesAlIniciar L488
```

## C. Correspondencia diagrama ↔ código

| Paso | Emisor | Receptor | Acción | Archivo y líneas | Instrucción |
|---|---|---|---|---|---|
| 1 | Usuario | Navegador | Abrir URL | — | Navegador |
| 2 | Navegador | Servidor | GET HTML | `index.html` | Servido estático |
| 3 | HTML | Navegador | Cargar CSS | `index.html` L9 | `<link rel="stylesheet">` |
| 4 | HTML | Navegador | Cargar helper | `index.html` L61 | `<script src="./db-helper.js">` |
| 5 | HTML | Navegador | Cargar app | `index.html` L62 | `<script src="./app.js">` |
| 6 | app.js | DOM | getElementById | `app.js` L5-12 | Captura nodos |
| 7 | app.js | Navegador | register SW | `app.js` L375-376 | `register('./sw.js')` |
| 8 | app.js | IndexedDB | Leer cola | `app.js` L70-71, L485 | `renderizarColaOutbox` |
| 9 | app.js | app.js | Recuperar pendientes | `app.js` L452-480, L488 | `recuperarPendientesAlIniciar` |

## D. Recorrido físico

1. Abre `index.html`.  
2. Ve L61–62: primero `db-helper.js`, luego `app.js` (orden obligatorio).  
3. Abre `app.js` L5–12: IDs del DOM.  
4. Baja a L449–492: arranque.  
5. Ctrl+F `registrarServiceWorker` → L369.  
6. Ctrl+F `renderizarColaOutbox` → L70.  
7. Ctrl+F `recuperarPendientesAlIniciar` → L452.

## E. Declarar vs ejecutar

Las `function nombre()` se **declaran** al cargar el script. Se **ejecutan** cuando alguien las llama (arranque L483–489, submit L416, etc.).

Si falta `db-helper.js`, `obtenerTodosLosRegistros` / `guardarRegistro` no existen → error al arrancar o al guardar.

## F. Comprobación

- Network: ver `index.html`, `db-helper.js`, `app.js`, `sw.js` 200.  
- Application → Service Workers: registrado.  
- Console: `[UI] Service Worker registrado. Scope: ...`

## G. Defensa

**P:** ¿Por qué `db-helper.js` antes que `app.js`?  
**R:** Porque `app.js` usa funciones globales del helper.  
**Repregunta:** ¿Y en el SW? → `importScripts('./db-helper.js')` al inicio de `sw.js` L1.

## H. Hipotético

Si inviertes scripts: `ReferenceError` al llamar `obtenerTodosLosRegistros` en el arranque.

---

# 3. IndexedDB desde cero

## A. Concepto

API del **navegador** para guardar objetos en el dispositivo, asociados a un **origen** (protocolo + host + puerto). No es SQL de servidor.

### Jerarquía

```text
Origen (http://localhost:5500)
  └── Base: pwa-outbox-db (versión 1)
        └── Object store: transacciones_pendientes
              └── Registros { id, titulo, descripcion, estado, fechaCreacion, fechaSincronizacion? }
```

### Registro de ejemplo (ilustrativo)

```js
{
  id: 3,                    // autoIncrement / keyPath
  titulo: "Falla válvula 4",
  descripcion: "Fuga observada",
  estado: "pendiente",      // o "sincronizado"
  fechaCreacion: 1730000000000,
  fechaSincronizacion: 1730000100000  // solo si sincronizado
}
```

| Propiedad | Significado |
|---|---|
| `id` | Llave primaria autoincremental |
| `titulo` / `descripcion` | Datos del formulario |
| `estado` | `pendiente` \| `sincronizado` (valores internos; UI muestra capitalizado) |
| `fechaCreacion` | Epoch ms al guardar |
| `fechaSincronizacion` | Epoch ms al marcar sincronizado |

### Comparación de almacenes

| Tecnología | Tipo | SW | Uso en esta app |
|---|---|---|---|
| localStorage | strings, síncrono | No | No se usa |
| sessionStorage | por pestaña | No | No se usa |
| Cache Storage | Request/Response | Sí | App Shell |
| IndexedDB | objetos | Sí | Outbox |
| Servidor | remoto | — | Solo simulado |

**Limitación:** IndexedDB puede borrarse (cuota, limpia sitio, políticas). No es backup eterno.

## B–H. (estructura / DevTools)

**Comprobar:** F12 → Application → IndexedDB → `pwa-outbox-db` → `transacciones_pendientes`. Refrescar la vista tras guardar.

**Defensa:** ¿Por qué no localStorage? → SW no lo tiene; es síncrono; no estructura objetos bien.

---

# 4. Mini-wrapper db-helper.js

## A. Concepto

Un **wrapper** traduce la API de eventos de IndexedDB a `Promise` para encadenar con `fetch` y el SW.

**Encapsular:** la UI no escribe `indexedDB.open` a mano; llama `guardarRegistro`, etc.

**Por qué separado:** misma lógica en página y SW; sin DOM.

**Carga:** `<script>` en página → globales en `window`. `importScripts` en SW → globales en `self`. **Dos cargas, dos contextos**, mismo origen IndexedDB.

## B. Tabla de funciones

| Función | Parámetros | Retorno | Operación | Quién llama | Quién recibe |
|---|---|---|---|---|---|
| `abrirDB` L5 | — | `Promise<IDBDatabase>` | open | las otras 4 | callback `.then` |
| `guardarRegistro` L42 | `datos` objeto | `Promise<number>` id | add | `procesarEnvioReporte` | id |
| `obtenerTodosLosRegistros` L94 | — | `Promise<Array>` | getAll | render, sync, purga, recuperar | arrays |
| `eliminarRegistro` L145 | `id` | `Promise<boolean>` | delete | `purgarSincronizados` | true |
| `actualizarEstadoRegistro` L184 | `id`, `nuevoEstado` | `Promise<boolean>` | get+put | SW y fallback | true |

## D. Recorrido

Abre `db-helper.js` → L1–3 constantes → L5 `abrirDB` → L42 `guardarRegistro` → etc.

## G. Defensa

**P:** ¿Es un módulo ES?  
**R:** No. Son funciones globales en script clásico / `importScripts`. Sin `import`/`export`.

---

# 5. Apertura y creación de la base de datos

## A. Concepto

`abrirDB()` envuelve `indexedDB.open('pwa-outbox-db', 1)`.

## B. Diagrama

```mermaid
sequenceDiagram
  autonumber
  participant CALL as app.js / sw.js
  participant H as abrirDB db-helper.js
  participant P as Promise
  participant IDB as indexedDB
  participant REQ as IDBOpenDBRequest

  CALL->>H: abrirDB()
  H->>P: new Promise(executor)
  H->>IDB: open(DB_NAME, DB_VERSION)
  IDB-->>REQ: request
  alt Primera vez o sube versión
    IDB->>H: onupgradeneeded
    H->>IDB: createObjectStore(STORE_NAME, {keyPath:'id', autoIncrement:true})
  end
  IDB->>H: onsuccess
  H->>P: resolve(db)
  P-->>CALL: IDBDatabase
```

## C. Tabla

| Paso | Emisor | Receptor | Acción | Líneas | Instrucción |
|---|---|---|---|---|---|
| 1 | Consumidor | `abrirDB` | llamar | L5 | `abrirDB()` |
| 2 | `abrirDB` | Promise | crear | L6 | `new Promise` |
| 3 | executor | indexedDB | open | L7 | `indexedDB.open` |
| 4 | Navegador | handler | upgrade | L10-17 | `onupgradeneeded` |
| 5 | handler | DB | create store | L13-16 | `createObjectStore` |
| 6 | Navegador | handler | success | L20-26 | `resolve(db)` |
| 7 | Navegador | handler | error | L28-34 | `reject` |
| 8 | Navegador | handler | blocked | L36-38 | warn (otras pestañas) |

## E. Línea a línea (`abrirDB` L5–39)

1. `return new Promise` — devuelve promesa inmediata.  
2. `indexedDB.open(DB_NAME, DB_VERSION)` — pide BD v1.  
3–4. Nombre y versión enteros.  
5. `request` = IDBOpenDBRequest.  
6–11. `onupgradeneeded`: solo si nueva o versión mayor; crea store si no existe.  
12. `event.target.result` = IDBDatabase en upgrade.  
13–16. `keyPath: 'id'`, `autoIncrement: true`.  
17–26. `onsuccess` → `resolve(db)` (con flag `settled` anti doble settle).  
27–34. `onerror` → `reject`.  
35–38. `onblocked` — otra conexión no cerró.

### Escenarios

- **Primera apertura:** upgrade + success.  
- **Ya existe v1:** solo success (no upgrade).  
- **Crear otro store sin subir versión:** upgrade no corre → store no se crea.  
- **Abrir con versión menor:** error `VersionError` (comportamiento API).

## G. Defensa

**P:** ¿Quién dispara `onupgradeneeded`?  
**R:** El navegador, al abrir con versión nueva/mayor.  
**Repregunta:** ¿Cada reload? → No.

---

# 6. CREATE: guardarRegistro()

## B. Diagrama

```mermaid
sequenceDiagram
  autonumber
  participant APP as procesarEnvioReporte
  participant G as guardarRegistro
  participant A as abrirDB
  participant TX as IDBTransaction readwrite
  participant ST as IDBObjectStore
  participant REQ as IDBRequest add

  APP->>G: guardarRegistro(registro)
  G->>A: abrirDB()
  A-->>G: db
  G->>TX: db.transaction([STORE], 'readwrite')
  G->>ST: tx.objectStore(STORE)
  G->>REQ: store.add(datos)
  REQ-->>G: onsuccess → idGenerado
  Note over TX: Puede aún abortar
  TX-->>G: oncomplete
  G-->>APP: resolve(idGenerado)
```

## C. Tabla

| Paso | Emisor | Receptor | Acción | Líneas |
|---|---|---|---|---|
| 1 | app.js | guardarRegistro | llama | L204 |
| 2 | guardarRegistro | abrirDB | abre | L43 |
| 3 | — | transaction | readwrite | L46 |
| 4 | — | store.add | inserta | L50 |
| 5 | Navegador | req.onsuccess | id | L52-54 |
| 6 | Navegador | tx.oncomplete | resolve id | L64-70 |
| 7 | Navegador | onabort/onerror | reject | L73-89 |

## E. `req.onsuccess` vs `tx.oncomplete`

- **onsuccess (request):** esa operación `add` terminó y hay key.  
- **oncomplete (transaction):** la transacción completa finalizó OK.  
- Si resolvieras solo en onsuccess, podrías “confirmar” antes de un abort posterior.  
- `oncomplete` **no** es garantía física de disco en todos los SO; es confirmación a nivel IndexedDB de transacción exitosa.

## Conexiones reales a `guardarRegistro`

Solo desde `procesarEnvioReporte` (`app.js` L204), con estado `sincronizado` o `pendiente`.

---

# 7. READ: obtenerTodosLosRegistros()

## B. Diagrama

```mermaid
sequenceDiagram
  autonumber
  participant C as Consumidor
  participant O as obtenerTodosLosRegistros
  participant TX as transaction readonly
  participant REQ as getAll

  C->>O: obtenerTodosLosRegistros()
  O->>TX: readonly
  O->>REQ: store.getAll()
  REQ-->>O: onsuccess → resultado
  TX-->>O: oncomplete → resolve(resultado||[])
  O-->>C: Array
```

## Quién la llama (código real)

| Llamador | Archivo | Líneas |
|---|---|---|
| `renderizarColaOutbox` | app.js | L71 |
| `sincronizarPendientesFallback` | app.js | L258 |
| `purgarSincronizados` | app.js | L341 |
| `recuperarPendientesAlIniciar` | app.js | L457 |
| `sincronizarPendientesSW` | sw.js | L96 |

Tras recargar, la UI vuelve a leer IndexedDB → los reportes reaparecen.

---

# 8. UPDATE: actualizarEstadoRegistro()

## B. Diagrama pendiente → sincronizado

```mermaid
sequenceDiagram
  autonumber
  participant M as SW o fallback
  participant U as actualizarEstadoRegistro
  participant TX as readwrite
  participant G as store.get
  participant P as store.put

  M->>U: (id, 'sincronizado')
  U->>TX: transaction readwrite
  U->>G: get(id)
  G-->>U: registro
  U->>U: registro.estado = nuevoEstado
  U->>U: fechaSincronizacion = Date.now()
  U->>P: put(registro)
  TX-->>U: oncomplete → resolve(true)
```

## E. add vs put

- `add`: falla si la key existe.  
- `put`: inserta o sobrescribe. Aquí se usa put tras get.

**readonly** no permite put.

## Quién llama

| Llamador | Líneas |
|---|---|
| `sincronizarPendientesSW` | sw.js L123 |
| `sincronizarPendientesFallback` | app.js L286 |

Actualizar estado local **no** implica que el servidor haya almacenado el recurso (JSONPlaceholder solo simula).

---

# 9. DELETE: eliminarRegistro() y purga

## B1. Eliminación individual

`eliminarRegistro(id)` L145–182: transaction readwrite → `store.delete(id)` → resolve en `tx.oncomplete`.

## B2. Purga

```mermaid
sequenceDiagram
  autonumber
  actor U as Usuario
  participant BTN as #btn-purgar
  participant APP as purgarSincronizados
  participant IDB as IndexedDB

  U->>BTN: click
  BTN->>APP: listener L428-432
  APP->>IDB: obtenerTodosLosRegistros
  APP->>APP: filter estado === 'sincronizado'
  APP->>IDB: Promise.all(map eliminarRegistro)
  APP->>APP: renderizarColaOutbox
```

## C. Tabla purga

| Paso | Acción | Líneas |
|---|---|---|
| 1 | HTML botón | index.html L55 |
| 2 | click listener | app.js L428-432 |
| 3 | purgarSincronizados | L340 |
| 4 | getAll | L341 |
| 5 | filter sincronizado | L343-345 |
| 6 | map eliminarRegistro | L352-354 |
| 7 | Promise.all | L356 |
| 8 | mensaje / render | L357, L360-361 |

**Pendientes no se borran** por el filtro.  
`Promise.all` de deletes **no** es una sola transacción atómica IndexedDB: unos pueden borrar y otro fallar.

---

# 10. Registro de un reporte y manipulación del DOM

## B. Diagrama

```mermaid
sequenceDiagram
  autonumber
  actor U as Usuario
  participant F as #form-incidencia
  participant APP as listener submit
  participant P as procesarEnvioReporte

  U->>F: escribe título/descripcion
  U->>F: Guardar reporte
  F->>APP: submit
  APP->>APP: preventDefault L404
  APP->>APP: trim values L406-407
  alt vacío
    APP->>APP: mensaje validación L410
  else ok
    APP->>P: procesarEnvioReporte(titulo, descripcion) L416
  end
```

## C. Conexión HTML ↔ JS ↔ CSS

| ID HTML | Variable JS | Uso |
|---|---|---|
| `form-incidencia` L28 | `formIncidencia` L5 | submit |
| `titulo` L32 | `inputTitulo` L6 | value |
| `descripcion` L42 | `inputDescripcion` L7 | value |
| `btn-enviar` L48 | `btnEnviar` L11 | disabled |
| `badge-red` L20 | `badgeRed` L8 | Conectado/Sin conexión |
| `lista-outbox` L57 | `listaOutbox` L9 | render |
| `btn-purgar` L55 | `btnPurgar` L10 | click |
| `mensaje-estado` L23 | `mensajeEstado` L12 | mensajes |

Sin `preventDefault`: el formulario recargaría la página y cortaría el flujo JS.

---

# 11. Envío ONLINE: éxito a la primera

## B. Diagrama

```mermaid
sequenceDiagram
  autonumber
  actor U as Usuario
  participant APP as app.js
  participant API as JSONPlaceholder
  participant DBH as guardarRegistro
  participant IDB as IndexedDB
  participant DOM as lista-outbox

  U->>APP: submit
  APP->>API: POST {title, body} L160-164
  API-->>APP: response.ok
  APP->>APP: exitoHttp true L174
  APP->>DBH: guardarRegistro(estado sincronizado) L204
  DBH->>IDB: add + oncomplete
  IDB-->>APP: id
  APP->>DOM: mensaje "Reporte guardado." L207
  APP->>DOM: renderizarColaOutbox L238
  Note over SW: sw.js no participa en el POST inicial<br/>(fetch handler ignora non-GET L56-58)
```

## E. HTTP

- `fetch` devuelve Promise de `Response`.  
- `response.ok` true para 200–299.  
- 201 de JSONPlaceholder cuenta como ok.  
- 404/500: **no** rechazan fetch solos; tu código mira `!respuesta.ok` L167.  
- Estado `sincronizado` = “HTTP OK + guardado local”, **no** “el servidor lo archivó para siempre”.

## G. Defensa

**P:** ¿El SW envía el primer POST?  
**R:** No. Lo hace `app.js`. El SW solo deja pasar non-GET.

---

# 12. Envío OFFLINE: creación de un pendiente

## B. Diagrama

```mermaid
sequenceDiagram
  autonumber
  actor U as Usuario
  participant APP as app.js
  participant API as Red/API
  participant IDB as IndexedDB
  participant SM as SyncManager
  participant SW as sw.js

  U->>APP: Guardar sin red
  APP->>API: POST
  API-->>APP: reject / Failed to fetch
  APP->>APP: exitoHttp false L185-190
  APP->>IDB: guardarRegistro pendiente L196,L204
  IDB-->>APP: id
  APP->>APP: mensaje aviso L217-219
  APP->>SM: registrarSyncReportes L222
  SM-->>APP: ok o fail
  alt register ok
    Note over SW: Trabajo agendado; SW aún no corre
  else register fail o sin Sync
    APP->>APP: forzarFallbackOutbox=true
    opt navigator.onLine
      APP->>APP: sincronizarPendientesFallback L223-226
    end
  end
  APP->>APP: renderizarColaOutbox
```

## Orden crítico

**Primero** `guardarRegistro` (confirmado), **después** `sync.register`.  
Si registraras sync antes de confirmar IDB, el SW podría correr sin encontrar el pendiente.

`navigator.onLine` no prueba que JSONPlaceholder sea alcanzable → puedes tener pendientes “con Wi‑Fi”.

---

# 13. Separación de errores HTTP e IndexedDB

## Diagramas conceptuales

**Error de red:** fetch rechaza → `exitoHttp: false` → intenta guardar `pendiente`.  
**Error HTTP:** `!response.ok` → mismo camino pendiente.  
**Error IndexedDB:** el `.catch` de `guardarRegistro` L231-235 → mensaje “No se pudo guardar” → **no** se trata como offline mágico.

## Riesgos reales de esta implementación

1. **POST primero, persistir después:** si HTTP OK y luego falla IndexedDB, el usuario ve error de guardado aunque el POST pudo haber llegado a JSONPlaceholder (simulado).  
2. Un `catch` único al final de `fetch().then(guardar)` (como en algunas guías) mezclaría fallos BD con red; **tu código los separa** normalizando HTTP antes (L165–191) y capturando BD aparte (L231–235).  
3. Si fallan POST **e** IndexedDB, el reporte puede perderse (no hay cola previa al intento).

---

# 14. Renderizado de la cola Outbox

## B. Diagrama

```mermaid
sequenceDiagram
  autonumber
  participant APP as renderizarColaOutbox
  participant IDB as obtenerTodosLosRegistros
  participant UL as #lista-outbox

  APP->>IDB: getAll
  IDB-->>APP: registros
  APP->>UL: vacía hijos L73-75
  alt length 0
    APP->>UL: li.lista-vacia texto L78-81
  else hay datos
    APP->>APP: sort por fechaCreacion desc
    loop cada item
      APP->>UL: li + p.item-titulo textContent
      APP->>UL: span.estado + fecha
    end
  end
```

- Usa **`textContent`** (L80, L95, L102) → no interpreta HTML del usuario.  
- Clases CSS: `.estado.pendiente`, `.estado.sincronizado` (`styles.css`).  
- Disparadores de render: tras envío L238, fallback L319/327, purga L361, message SW L398, arranque L485.

---

# 15. Service Worker: contexto y ciclo de vida

## A. Concepto

Worker dirigido por eventos; `self` en lugar de `window`; **sin DOM**.

## B. Diagrama

```mermaid
sequenceDiagram
  autonumber
  participant APP as app.js
  participant NAV as Navegador
  participant SW as sw.js
  participant CACHE as Cache Storage

  APP->>NAV: register('./sw.js') L376
  NAV->>SW: descarga / evalúa
  SW->>SW: importScripts db-helper L1
  NAV->>SW: install
  SW->>CACHE: open static-outbox-v3 + addAll L21-25
  SW->>SW: skipWaiting L27
  NAV->>SW: activate
  SW->>CACHE: delete caches != v3 L38-44
  SW->>SW: clients.claim L48
```

## E. Estados

Registrar → instalar → (waiting) → activar → controlar clientes.  
`ready` = registration activa lista.  
`controller` = SW que controla **esta** página (puede ser null tras primer register hasta reload, salvo claim).

---

# 16. importScripts y acceso compartido a IndexedDB

```mermaid
sequenceDiagram
  autonumber
  participant APP as app.js contexto window
  participant SW as sw.js contexto self
  participant FILE as db-helper.js archivo
  participant IDB as IndexedDB origen

  Note over APP: script tag carga FILE → funciones en window
  Note over SW: importScripts FILE → funciones en self
  APP->>IDB: guardarRegistro / getAll
  SW->>IDB: getAll / actualizarEstadoRegistro
  Note over IDB: Misma BD del origen; memoria JS distinta
```

Si `db-helper` usara `document` → fallaría en el SW.

---

# 17. Registro de Background Sync

## B. Diagrama

```mermaid
sequenceDiagram
  autonumber
  participant APP as registrarSyncReportes
  participant NAV as navigator.serviceWorker
  participant REG as ServiceWorkerRegistration
  participant SM as SyncManager
  participant SW as sw.js

  APP->>APP: soportaBackgroundSync? L122
  alt no SyncManager
    APP->>APP: forzarFallbackOutbox=true; return false
  else sí
    APP->>NAV: ready L130
    NAV-->>APP: registration
    APP->>SM: registration.sync.register('sync-reportes') L138
    SM-->>APP: promesa ok
    Note over SW: Aún NO ejecuta sync; solo queda agendado
  end
```

**Quién “recibe” el tag al registrar:** SyncManager del navegador (agenda).  
**Quién ejecuta después:** `sw.js` en el evento `sync`.  
El tag **no lleva** los reportes; los reportes están en IndexedDB.

Registrar varias veces el mismo tag suele **reemplazar/agrupar**, no crear N colas distintas (comportamiento típico de la API).

---

# 18. Background Sync: quién recibe y ejecuta el evento sync

## B. Diagrama completo

```mermaid
sequenceDiagram
  autonumber
  participant SM as SyncManager
  participant SW as sw.js listener
  participant FN as sincronizarPendientesSW
  participant IDB as IndexedDB
  participant API as JSONPlaceholder
  participant APP as app.js

  SM->>SW: SyncEvent tag=sync-reportes
  SW->>SW: if event.tag === TAG_SYNC L165
  SW->>SW: waitUntil(...) L166
  SW->>FN: sincronizarPendientesSW()
  FN->>IDB: obtenerTodosLosRegistros
  FN->>FN: filter pendiente
  loop cada pendiente
    FN->>API: POST
    alt ok
      FN->>IDB: actualizarEstadoRegistro sincronizado
    else fail
      FN->>FN: {ok:false} conserva pendiente
    end
  end
  FN->>APP: postMessage OUTBOX_SINCRONIZADO
  alt hay fallos
    FN-->>SM: throw (reintento posible)
  end
```

### Respuesta exacta: ¿Quién recibe sync-reportes?

1. **Registra el tag:** `app.js` → `registration.sync.register`.  
2. **Administra:** SyncManager (navegador).  
3. **Dispara el evento:** navegador.  
4. **Recibe y ejecuta:** listener en `sw.js` L162–176.

Conexión app↔sw: mismo string `TAG_SYNC` / `sync-reportes` (`app.js` L2, `sw.js` L5).

---

# 19. event.waitUntil() en profundidad

Usado en `install` L20, `activate` L34, `sync` L166.

Extiende la vida del **ExtendableEvent** hasta que la promesa termine.  
No “congela” todo JS. No garantiza tiempo ilimitado.  
Distinto de `respondWith` (solo fetch).

Si omites `waitUntil` en sync: el navegador puede dar por terminado el evento antes de acabar los POST.

---

# 20. Motor de sincronización y Promise.all()

`sincronizarPendientesSW` L93–159:

- `map` → array de promesas que **nunca rechazan** hacia afuera del ítem (catch → `{ok:false}`).  
- `Promise.all` espera todas.  
- Si hubo éxitos → `notificarClientesActualizacion`.  
- Si hubo fallos → `throw` para que `waitUntil` falle y el navegador pueda reintentar.  
- `Promise.all` **no cancela** las demás tareas.

---

# 21. postMessage: comunicación SW ↔ página

## B. Diagrama

```mermaid
sequenceDiagram
  autonumber
  participant SW as notificarClientesActualizacion
  participant CL as clients.matchAll
  participant W as WindowClient
  participant APP as message listener

  SW->>CL: matchAll window includeUncontrolled L82
  CL-->>SW: clientes
  loop cada cliente
    SW->>W: postMessage {tipo, timestamp} L85-88
  end
  W->>APP: event message L392
  APP->>APP: if tipo OUTBOX_SINCRONIZADO
  APP->>APP: renderizarColaOutbox L398
```

El mensaje **no** trae los reportes; solo avisa. La página **vuelve a leer** IndexedDB.

**Defensa:** ¿Por qué el SW no pinta el HTML? → No tiene DOM.

---

# 22. Sincronización con la pestaña cerrada

```mermaid
sequenceDiagram
  autonumber
  participant SM as SyncManager
  participant SW as sw.js
  participant IDB as IndexedDB
  participant APP as app.js

  Note over APP: Pestaña cerrada
  SM->>SW: sync
  SW->>IDB: actualiza sincronizados
  SW->>APP: postMessage
  Note over APP: Sin receptor; datos ya en IDB
  Note over APP: Usuario reabre
  APP->>IDB: renderizarColaOutbox al iniciar
```

No está **garantizado** que sync corra con navegador totalmente cerrado; depende del navegador/SO.

---

# 23. Fallback sin SyncManager

## Variables reales

| Variable / función | Líneas | Rol |
|---|---|---|
| `soportaBackgroundSync` | L14-16 | SyncManager in window |
| `debeUsarFallbackUI` | L18-23 | forzar o !soporte |
| `forzarFallbackOutbox` | L4, L123,133,139,145 | flag |
| `syncFallbackEnCurso` | L3, L250-255, L331-335 | mutex UI |
| `registrarSyncReportes` | L121-152 | register o activar flag |
| `sincronizarPendientesFallback` | L242-338 | motor UI |
| `recuperarPendientesAlIniciar` | L452-480 | al abrir |
| `online` listener | L435-442 | dispara fallback |

## Escenario A — Sin SyncManager

No llama `sync.register` (sale en L122-128). Pendiente en IDB. Luego `online` → fallback.

## Escenario B — Register falla

`catch` L144-151 → `forzarFallbackOutbox = true`. Si `navigator.onLine`, puede llamar fallback inmediato L223-226.

## Escenario C — Vuelve conexión

`window` `online` → si `debeUsarFallbackUI()` → `sincronizarPendientesFallback`.

## Escenario D — Reabrir app

`recuperarPendientesAlIniciar`: re-register o fallback.

En fallback **no** hace falta postMessage del SW: la página misma pinta.

**Limitación:** con pestaña cerrada, el fallback de `online` no corre.

---

# 24. Evitar envíos duplicados y condiciones de carrera

**Correcto (Chrome + Sync OK):** `online` no ejecuta fallback (`debeUsarFallbackUI` false). Solo SW reenvía.

**Incorrecto hipotético:** UI y SW leen el mismo pendiente y hacen dos POST.

**Qué hace el código:** coordina en **página** con flags. Esas variables **no** existen en el SW. Varias pestañas = varios `app.js` (límites).  

**Honestidad:** evita solapes comunes; **no** garantiza exactly-once. Modelo típico: **at-least-once**. Idempotencia remota no existe en JSONPlaceholder.

---

# 25. Conectividad online / offline / navigator.onLine

```mermaid
sequenceDiagram
  autonumber
  participant NAV as Navegador
  participant WIN as window
  participant APP as app.js
  participant BADGE as #badge-red

  NAV->>WIN: online / offline
  WIN->>APP: listeners L435 / L445
  APP->>APP: actualizarIndicadorRed L39-43
  APP->>BADGE: textContent Conectado / Sin conexión
  opt online y debeUsarFallbackUI
    APP->>APP: sincronizarPendientesFallback
  end
```

`navigator.onLine` puede mentir. El **resultado del POST** manda.  
Offline DevTools ≠ desconexión real para el SW.

---

# 26. Cache Storage y funcionamiento offline

Estrategia: **cache-first** en GET (`sw.js` L53-77). Non-GET no se intercepta.

Precache `STATIC_FILES` L7-16. Versión `static-outbox-v3`.

```mermaid
sequenceDiagram
  autonumber
  participant NAV as Navegador
  participant SW as fetch handler
  participant C as Cache
  participant R as Red

  NAV->>SW: GET ./app.js
  SW->>C: match
  alt hit
    C-->>NAV: response
  else miss
    SW->>R: fetch
    R-->>NAV: response
  end
```

POST a JSONPlaceholder: SW hace `return` temprano L56-58 → va a red, **no** a caché.

---

# 27. Promesas, callbacks y asincronía

En este proyecto:

- IndexedDB nativo → **callbacks** (`onsuccess`) envueltos en `new Promise`.  
- `fetch`, `caches`, `register`, `sync.register` → **promesas nativas**.  
- Cadenas `.then/.catch` (restricción académica: sin `async/await`).  
- `Promise.all` en SW L134 y purga/fallback.

Si olvidas `return` de una promesa interna, la cadena externa no espera.  
Si nunca `resolve`/`reject`, la promesa queda pending.

---

# 28. Manifest, instalación y GitHub Pages

`manifest.json` real: name/short_name Reportes, `start_url` `./index.html`, `scope` `./`, `display` `standalone`, colores, iconos relativos.

Rutas `./` permiten Pages en `/pwa-outbox-practica/`.  
`register('/sw.js')` buscaría en la raíz del dominio → rompe en Pages.  

Remoto verificado: `https://github.com/M4ltin12/pwa-outbox-practica.git`.  
Pages: confirmar en Settings; no inventar estado de despliegue.

No hay botón de instalación custom en el código.

---

# 29. Demostraciones prácticas reproducibles

## A. Ejecutar

```powershell
cd "C:\Users\anton\10 cuatri\Narvaes\pwa-outbox-practica"
py -m http.server 5500
```

Abrir `http://localhost:5500/` — **nunca** `file://`.

| Demo | Acción | Observar | Ctrl+F | Líneas | Decir |
|---|---|---|---|---|---|
| B IndexedDB | Application → IDB | store y campos | `DB_NAME` | db-helper 1-3 | Aquí está la cola |
| C Online | Guardar | Network POST 2xx + Sincronizado | `procesarEnvioReporte` | app 154 | POST OK luego guardar |
| D Offline | Network Offline + guardar | Pendiente + IDB | `exitoHttp: false` | app 185-196 | Falló HTTP, guardé pendiente |
| E Reload | F5 offline | Lista persiste | `renderizarColaOutbox` | app 70 | Leo IndexedDB otra vez |
| F Sync tags | Consola `getTags()` | `sync-reportes` o vacío | `TAG_SYNC` | app 2 | Tag agendado |
| G sync | Application → Sync / SW | logs `[SW-Sync]` | `addEventListener('sync'` | sw 162 | El SW recibe el evento |
| H postMessage | listener consola + sync | `{tipo:'OUTBOX_SINCRONIZADO'}` | `OUTBOX_SINCRONIZADO` | sw 86, app 393 | Aviso sin DOM |
| I Reconexión | Online tras pendientes | Estado sincronizado | `actualizarEstadoRegistro` | db-helper 184 | get+put |
| J Fallback | Sin Sync / forzar | logs Fallback | `sincronizarPendientesFallback` | app 242 | Reenvía la página |
| K Purga | Eliminar enviados | Solo sync borrados | `purgarSincronizados` | app 340 | Filtro sincronizado |
| L SW | Application → SW | activated, scope | `register('./sw.js')` | app 376 | Scope relativo |
| M Cache | Cache Storage v3 | archivos shell | `STATIC_FILES` | sw 7-16 | App Shell |
| N Offline UI | Reload offline | HTML/CSS cargan | `caches.match` | sw 61 | cache-first |
| O Pestaña cerrada | Cerrar, reconectar, reabrir | Datos sync en IDB | `sincronizarPendientesSW` | sw 93 | postMessage pudo no tener receptor |
| P Manifest | Application → Manifest | start_url scope | manifest.json | todo | Rutas ./ |

*Estas demos son **procedimientos**; no se marcan aquí como “ya ejecutadas” en esta sesión de documentación.*

---

# 30. Preguntas anticipadas del profesor

Clasificación: **I** imprescindibles · **P** probables · **A** avanzadas.

### Cadena Background Sync (I)

1. **¿Cómo funciona Background Sync aquí?**  
   Registro `sync-reportes` tras pendiente; el navegador dispara `sync` en el SW; reenvía desde IndexedDB.  
   Código: app L222, L138; sw L162-176.  
   **Repregunta:** ¿Quién registra el tag? → `app.js` `registrarSyncReportes`.  
   **Rep:** ¿Archivo? → `app.js` L121-152.  
   **Rep:** ¿Quién recibe el tag? → SyncManager agenda; SW recibe el **evento**.  
   **Rep:** ¿Qué tiene `event`? → `event.tag`, y usamos `waitUntil`.  
   **Rep:** ¿De dónde salen los reportes? → `obtenerTodosLosRegistros` + filter pendiente sw L96-98.  
   **Rep:** ¿Si uno falla? → `{ok:false}`, se conserva; throw parcial L152-155.  
   **Rep:** ¿Cómo se entera la UI? → `postMessage` + listener app L392-399.  
   **Rep:** ¿Por qué el SW no pinta HTML? → Sin DOM.

### IndexedDB (I)

2. ¿Por qué IndexedDB? → Estructurado, async, visible al SW.  
3. ¿Qué es `onupgradeneeded`? → Migración/creación esquema db-helper L10-17.  
4. ¿Si no subo versión? → No corre upgrade.  
5. ¿`onsuccess` vs `oncomplete`? → Request vs transacción L52-54 vs L64-70.  
6. ¿readonly vs readwrite? → Solo lectura vs mutación.

### Outbox / fetch (I)

7. ¿Qué es Outbox aquí? → Cola local de mutaciones no confirmadas.  
8. ¿Qué hace `response.ok`? → app L167.  
9. ¿404 cae en catch de fetch? → No automáticamente; se normaliza.  
10. ¿JSONPlaceholder guarda? → No; simula.

### Fallback (I)

11. ¿Qué es fallback? → Reenvío desde `app.js` si no hay Sync operativo.  
12. ¿Quién escucha `online`? → window → app L435.  
13. ¿Por qué no siempre fallback? → Evitar doble POST con SW.

### Service Worker / caché (P)

14. ¿Qué cacheas? → STATIC_FILES sw L7-16.  
15. ¿Cacheas POST? → No L56-58.  
16. ¿`importScripts`? → sw L1.  
17. ¿`./sw.js` vs `/sw.js`? → Pages subdirectorio.

### Avanzadas (A)

18. ¿Exactly-once? → No garantizado; at-least-once típico.  
19. ¿Idempotencia? → Servidor no la ofrece.  
20. ¿Varias pestañas? → Flags solo por página; riesgo residual.  
21. ¿POST OK y falla IDB? → Mensaje error BD; posible desfase simulado.  
22. ¿`includeUncontrolled`? → sw L82; incluye ventanas aún no controladas.  
23. ¿`Promise.all` cancela? → No.  
24. ¿`event.lastChance`? → Concepto API; **no usado** en tu código.  
25. ¿`clients.claim`? → sw L48; toma control inmediato.

*(El documento completo de estudio debe ampliarse ensayando repreguntas en voz alta para cada fila del inventario caps. 32–33; abajo hay más trampa y el banco expandido en §31.)*

### Más preguntas rápidas (hasta ≥60 temas)

26–40: `keyPath`, `autoIncrement`, `getAll`, `add` vs `put`, `preventDefault`, `textContent` vs `innerHTML`, `trim`, badge CSS, `fechaSincronizacion`, `settled` flag, `onblocked`, `onabort`, `skipWaiting`, `activate` limpia cachés, `cache-first`, `respondWith`, `matchAll`, `MessageEvent`, `timestamp`, `TAG_SYNC` mismatch, `forzarFallbackOutbox`, `syncFallbackEnCurso`, `recuperarPendientesAlIniciar`.  

41–60: `navigator.serviceWorker.ready`, `registration.sync`, agrupación de tags, sync con pestaña cerrada, offline DevTools vs real, `standalone`, `scope` manifest vs SW, HTTPS Pages, localhost HTTP, primera visita offline, cuota IndexedDB, microtareas vs macrotareas (intro), olvidar `return` en then, nunca resolve, `map` que retorna promesas, filtro purga, fallo parcial delete, `clients.matchAll` vacío, mensaje sin listener, tipo mensaje distinto emisor/receptor, SW con `document`, helper sin promesas, race online+sync, at-least-once.

Para cada una en defensa: respuesta corta → señalar archivo/línea → demo DevTools.

---

# 31. Preguntas trampa y modificaciones hipotéticas

| Hipotético | Efecto observado | Por qué |
|---|---|---|
| Quitar `db-helper.js` | App rompe | Funciones undefined |
| Invertir scripts | Error al arrancar | app usa helper |
| Quitar `importScripts` | Sync SW falla al llamar getAll | Sin helper en SW |
| Resolver en `req.onsuccess` | Confirmación prematura | Transacción puede abortar |
| Quitar `tx.oncomplete` | Promesa no resuelve / mal | Falta resolve |
| `readonly` al guardar | Error put/add | Modo incorrecto |
| Quitar `preventDefault` | Recarga página | Submit nativo |
| Quitar `response.ok` | 500 se trataría como éxito JSON | No normalizas HTTP |
| Catch único = offline | Confundes error BD | Mentira UX |
| sync.register antes de guardar | SW corre sin dato | Orden incorrecto |
| Tag distinto app/sw | Sync no entra al if | L165 no coincide |
| Quitar `waitUntil` | Trabajo cortado | Ciclo de vida |
| Quitar filtro pendientes | Reenvía sincronizados | Dobles POST |
| Absorber errores sync | Navegador no reintenta | No throw |
| Quitar postMessage | IDB ok, UI vieja hasta reload | Sin aviso |
| Fallback siempre + Sync | Doble POST posible | Carrera |
| Quitar filtro purga | Borra pendientes | Pérdida datos |
| `/sw.js` en Pages | 404 SW | Ruta absoluta |
| Confiar `onLine` | Pendientes “online” | Servidor caído |
| Creer JSONPlaceholder persiste | Conclusión falsa | Solo simula |
| Creer exactly-once | Sobrepromesa | Sin idempotencia |
| Primera visita offline | Sin shell | Caché vacía |

---

# 32. Inventario técnico del proyecto

## Funciones

| Función | Archivo | Líneas | Quién llama | Retorno | Siguiente |
|---|---|---|---|---|---|
| abrirDB | db-helper | 5-39 | CRUD helpers | Promise db | transaction |
| guardarRegistro | db-helper | 42-91 | procesarEnvioReporte | Promise id | then UI |
| obtenerTodosLosRegistros | db-helper | 94-142 | varios | Promise[] | filter/render |
| eliminarRegistro | db-helper | 145-181 | purgar | Promise true | all |
| actualizarEstadoRegistro | db-helper | 184-248 | SW/fallback | Promise true | notify/render |
| procesarEnvioReporte | app | 154-239 | submit | Promise | render |
| registrarSyncReportes | app | 121-152 | tras pendiente | Promise bool | maybe fallback |
| sincronizarPendientesFallback | app | 242-338 | online/iniciar | Promise | render |
| renderizarColaOutbox | app | 70-118 | muchos | Promise | DOM |
| purgarSincronizados | app | 340-366 | click | Promise | render |
| registrarServiceWorker | app | 369-384 | arranque | Promise reg | render |
| recuperarPendientesAlIniciar | app | 452-480 | arranque | Promise | sync/fallback |
| sincronizarPendientesSW | sw | 93-159 | sync | Promise | postMessage |
| notificarClientesActualizacion | sw | 80-90 | tras sync OK | Promise | message |

## Variables clave

| Variable | Archivo | Inicial | Quién modifica | Rol |
|---|---|---|---|---|
| forzarFallbackOutbox | app L4 | false | registrarSync* | habilita fallback |
| syncFallbackEnCurso | app L3 | false | fallback | evita reentrada |
| TAG_SYNC | app/sw | sync-reportes | — | etiqueta |
| CACHE_STATIC_NAME | sw | static-outbox-v3 | — | versión caché |

## Eventos

| Evento | Dispara | Recibe | Archivo | Después |
|---|---|---|---|---|
| submit | Usuario/form | app listener | app 403 | procesarEnvio |
| click purga | Usuario | app | 428 | purgar |
| online/offline | Navegador | window app | 435/445 | badge / fallback |
| install/activate/fetch/sync | Navegador | sw | 18/32/53/162 | cache/sync |
| message | SW postMessage | app | 392 | render |
| onupgradeneeded/onsuccess/... | IndexedDB | db-helper | varios | resolve/reject |
| oncomplete/onabort | IDBTransaction | db-helper | varios | resolve/reject |

## Comunicación

| Emisor | Receptor | Canal | Datos |
|---|---|---|---|
| app | API | fetch POST | {title,body} |
| app | SyncManager | sync.register | tag |
| Navegador | sw | sync event | tag |
| sw | API | fetch POST | {title,body} |
| sw | app | postMessage | {tipo,timestamp} |
| app/sw | IndexedDB | helper | registros |

---

# 33. Mapa de llamadas entre funciones

```mermaid
flowchart TD
  submit[submit listener] --> PER[procesarEnvioReporte]
  PER --> GR[guardarRegistro]
  GR --> AB[abrirDB]
  PER --> RSR[registrarSyncReportes]
  RSR --> FB1[sincronizarPendientesFallback]
  online[online listener] --> FB1
  start[arranque] --> RSW[registrarServiceWorker]
  start --> RCO[renderizarColaOutbox]
  start --> REC[recuperarPendientesAlIniciar]
  REC --> RSR
  REC --> FB1
  RCO --> OT[obtenerTodosLosRegistros]
  OT --> AB
  FB1 --> OT
  FB1 --> AE[actualizarEstadoRegistro]
  AE --> AB
  purga[purgarSincronizados] --> OT
  purga --> EL[eliminarRegistro]
  EL --> AB
  syncEvt[sync listener] --> SPSW[sincronizarPendientesSW]
  SPSW --> OT
  SPSW --> AE
  SPSW --> NCA[notificarClientesActualizacion]
  NCA --> msg[message listener] --> RCO
```

---

# 34. Defensa oral de cinco minutos

| Tiempo | Qué hago | Archivo | Código | Qué digo |
|---|---|---|---|---|
| 0:00-0:35 | Muestro UI | index.html | formulario | Outbox: no pierdo reportes sin red |
| 0:35-1:25 | Application IDB + helper | db-helper.js | L5, L42, L184 | onupgradeneeded; oncomplete; get+put |
| 1:25-2:25 | Demo offline | app.js | L154-239 | Normalizo HTTP; guardo pendiente |
| 2:25-3:45 | SW sync + message | sw.js / app.js | L162, L80, L392 | Tag; waitUntil; postMessage |
| 3:45-4:20 | Fallback | app.js | L18, L242, L435 | Si no Sync, online reenvía |
| 4:20-5:00 | Limitaciones | — | — | JSONPlaceholder simula; Sync no es cron; at-least-once |

---

# 35. Resumen visual de emergencia

## Diagramas mínimos (repaso)

1. Arquitectura dos contextos (§1)  
2. abrirDB (§5)  
3. guardarRegistro (§6)  
4. ONLINE (§11)  
5. OFFLINE + register (§12)  
6. sync event (§18)  
7. postMessage (§21)  
8. fallback (§23)  
9. purga (§9)  
10. cache-first GET (§26)  

## Tablas express

| CRUD | Función |
|---|---|
| C | guardarRegistro |
| R | obtenerTodosLosRegistros |
| U | actualizarEstadoRegistro |
| D | eliminarRegistro |

| IndexedDB | Cache |
|---|---|
| Reportes | App Shell |
| Outbox | GET estáticos |

| Background Sync | Fallback |
|---|---|
| sw.js | app.js |
| evento sync | online / inicio |
| postMessage | render directo |

| onsuccess | oncomplete |
|---|---|
| Request | Transacción |

## 25 preguntas más probables

Outbox qué es · IndexedDB vs localStorage · onupgradeneeded · oncomplete · get+put · procesarEnvioReporte · response.ok · pendiente vs sincronizado · sync-reportes quién registra/recibe · waitUntil · postMessage quién recibe · por qué no DOM en SW · fallback · race · Promise.all · cache POST? · rutas ./ · JSONPlaceholder · pestaña cerrada · purga · importScripts · navigator.onLine · textContent · exactamente una vez · limitaciones.

## 15 trampas

Resolver en onsuccess · sync antes de guardar · tag distinto · quitar waitUntil · catch = offline · fallback+sync a la vez · /sw.js · creer persistencia remota · exactly-once · offline DevTools = SW offline · quitar filtro purga · quitar postMessage · primera visita offline · Promise.all atómico en deletes · credulidad onLine.

## Defensa 1 minuto

> «Reportes de campo usa Outbox: POST a JSONPlaceholder; si falla, IndexedDB pendiente; Sync o fallback reenvían; el SW avisa con postMessage. Confirmo escrituras en tx.oncomplete. Sin async/await. Limitación: API simulada y Sync no garantiza hora exacta.»

## Checklist 5 minutos antes

- [ ] `py -m http.server 5500`  
- [ ] Chrome + F12 Application  
- [ ] Un pendiente y un sincronizado de prueba  
- [ ] Señalar `guardarRegistro`, `procesarEnvioReporte`, `sync` listener, `postMessage`, fallback  
- [ ] Decir limitaciones sin que te las pregunten  

---

## Notas finales de validación

- Diagramas principales llevan tabla y/o recorrido a código real.  
- Líneas verificadas contra `app.js`, `db-helper.js`, `sw.js`, `index.html`, `manifest.json` del workspace actual.  
- Se distinguieron garantías reales vs limitaciones (JSONPlaceholder, Sync, exactly-once, DevTools offline).  
- No se inventó URL Pages como comprobada; remoto Git sí: `https://github.com/M4ltin12/pwa-outbox-practica.git`.  
- **No se modificó código de producción**; único archivo creado: este `DEFENSA_OUTBOX.md`.  
- Docs académicos / AGENTS / skills / README **no estaban** en el árbol actual; la guía se basó en el código fuente presente.

---

# Apéndice A — Banco completo de preguntas (≥60) con repreguntas

Formato: respuesta corta · explicación · archivo/líneas · repregunta · demo.

## Bloque IndexedDB (1–12)

**1. (I) ¿Qué es IndexedDB en tu app?**  
R: Base local del navegador para la cola Outbox.  
Exp: Guarda objetos reporte; la usan `app.js` y `sw.js` vía `db-helper.js`.  
Líneas: `db-helper.js` L1-3.  
Rep: ¿Dónde se ve? → Application → IndexedDB → `pwa-outbox-db`.  
Demo: guardar y refrescar el store.

**2. (I) ¿Por qué no localStorage?**  
R: Es síncrono y el SW no lo tiene.  
Rep: ¿Cache Storage? → Solo estáticos GET, no la cola.

**3. (I) ¿Qué hace onupgradeneeded?**  
R: Crea/migra el store al abrir con versión nueva.  
Líneas: L10-17.  
Rep: ¿Cada reload? → No.  
Rep: ¿Sin subir versión? → No se crea un store nuevo.

**4. (I) ¿Qué es keyPath y autoIncrement?**  
R: Llave `id` generada automáticamente.  
Líneas: L13-16.

**5. (I) Diferencia req.onsuccess y tx.oncomplete.**  
R: Request vs fin de transacción.  
Líneas: L52-54 vs L64-70.  
Rep: ¿Por qué no resolvés solo en onsuccess? → La tx aún puede abortar.

**6. (I) ¿Qué es una transacción readwrite?**  
R: Permite add/put/delete.  
Rep: ¿Y readonly? → Solo lectura (`obtenerTodosLosRegistros` L98).

**7. (P) ¿Qué es IDBRequest?**  
R: Objeto de una operación puntual (add, get, getAll) con onsuccess/onerror.

**8. (P) ¿Qué hace el flag settled?**  
R: Evita resolver/rechazar la promesa dos veces.  
Líneas: L8, L21-25, etc.

**9. (P) ¿Qué es onblocked?**  
R: Otra conexión impide el open/upgrade; se advierte en consola L36-38.

**10. (P) ¿Qué confirma realmente oncomplete?**  
R: Transacción IndexedDB exitosa; no disco físico garantizado en todos los SO.

**11. (A) ¿IndexedDB es backup eterno?**  
R: No; cuota, limpieza de sitio, políticas del navegador.

**12. (A) ¿Qué pasa con versión menor al abrir?**  
R: VersionError (comportamiento API).

## Bloque CRUD / helper (13–22)

**13. (I) ¿Qué funciones tiene el helper?**  
R: abrirDB, guardar, obtenerTodos, eliminar, actualizarEstado.  
Líneas: L5,42,94,145,184.

**14. (I) ¿Quién llama guardarRegistro?**  
R: Solo procesarEnvioReporte app L204.

**15. (I) ¿Quién llama actualizarEstadoRegistro?**  
R: SW L123 y fallback app L286.

**16. (I) add vs put.**  
R: add inserta; put inserta o reemplaza.

**17. (I) Flujo update.**  
R: get → mutar estado → put en misma tx readwrite L190-210.

**18. (P) ¿Qué retorna guardarRegistro?**  
R: Promise del id numérico.

**19. (P) ¿Por qué cerrás db.close()?**  
R: Liberar conexión tras complete/abort L69, etc.

**20. (A) ¿Helper = módulo ES?**  
R: No; globales de script/importScripts.

**21. (A) ¿Si helper usara document?**  
R: Rompería en el SW.

**22. (P) ¿Purga atómica?**  
R: No; Promise.all de deletes separados app L356.

## Bloque Outbox / HTTP (23–35)

**23. (I) ¿Qué es Outbox aquí?**  
R: Cola durable de POST no confirmados en IndexedDB.

**24. (I) ¿Es Transactional Outbox de backend?**  
R: No; adaptación académica cliente.

**25. (I) Explicá procesarEnvioReporte.**  
R: fetch → normaliza HTTP → guardar sincronizado/pendiente → sync/render.  
Líneas: L154-239.

**26. (I) ¿Qué body mandás?**  
R: `{ title, body }` L155-158 / L163.

**27. (I) ¿Qué es response.ok?**  
R: true si status 200–299 L167.

**28. (I) ¿HTTP 500 cae en catch de fetch?**  
R: No por sí solo; se detecta con !ok.

**29. (I) ¿Qué significa sincronizado?**  
R: HTTP OK + registro local; no persistencia remota real.

**30. (I) Separación error red vs IDB.**  
R: HTTP normalizado L165-191; catch BD L231-235.

**31. (P) ¿Riesgo POST-then-save?**  
R: POST OK y falla IDB → mensaje error local; desfase posible.

**32. (P) ¿navigator.onLine basta?**  
R: No; manda el POST.

**33. (I) ¿JSONPlaceholder persiste?**  
R: No; simula.

**34. (P) ¿textContent por qué?**  
R: Evita interpretar HTML del usuario L95.

**35. (A) ¿innerHTML?**  
R: No se usa para datos de usuario en el render.

## Bloque Service Worker (36–45)

**36. (I) ¿Qué es un SW?**  
R: Script event-driven sin DOM.

**37. (I) ¿Cómo lo registrás?**  
R: register('./sw.js') L376.

**38. (I) ¿importScripts?**  
R: Carga helper en SW L1.

**39. (I) ¿Qué cacheás?**  
R: STATIC_FILES L7-16 en static-outbox-v3.

**40. (I) ¿Interceptás POST?**  
R: No; early return L56-58.

**41. (P) ¿skipWaiting / clients.claim?**  
R: Activa y controla pronto L27, L48.

**42. (P) ¿cache-first?**  
R: match caché; si no, red L61-68.

**43. (I) ¿./sw.js vs /sw.js?**  
R: Relativo para subdirectorio Pages.

**44. (A) ¿Primera visita offline?**  
R: Sin precache previo no hay shell.

**45. (P) ¿self vs window?**  
R: SW usa self; no hay window/document.

## Bloque Sync / postMessage / fallback (46–65)

**46. (I) ¿Quién registra sync-reportes?**  
R: registrarSyncReportes app L138.

**47. (I) ¿Quién recibe el evento sync?**  
R: Listener sw.js L162.

**48. (I) Diferenciá SyncManager vs SW.**  
R: SyncManager agenda; SW ejecuta.

**49. (I) ¿El tag lleva reportes?**  
R: No; están en IndexedDB.

**50. (I) ¿waitUntil?**  
R: Extiende vida del evento hasta la promesa L166.

**51. (I) ¿Si falla un pendiente en SW?**  
R: Se marca ok:false; se conserva; throw parcial L152-155.

**52. (I) ¿Quién envía postMessage?**  
R: notificarClientesActualizacion L85-88.

**53. (I) ¿Quién lo recibe?**  
R: navigator.serviceWorker message app L392.

**54. (I) ¿Qué trae event.data?**  
R: `{ tipo: 'OUTBOX_SINCRONIZADO', timestamp }`.

**55. (I) ¿Por qué releer IndexedDB?**  
R: El mensaje no trae la lista.

**56. (I) ¿Pestaña cerrada y postMessage?**  
R: Sin receptor; datos ya actualizados en IDB.

**57. (I) ¿Qué es fallback?**  
R: Reenvío desde app si Sync no opera L242.

**58. (I) ¿debeUsarFallbackUI?**  
R: true si forzar o no hay SyncManager L18-23.

**59. (I) ¿Por qué no fallback siempre en Chrome?**  
R: Evitar doble POST con SW.

**60. (I) ¿forzarFallbackOutbox cuándo?**  
R: Sin Sync o register fallido L123,133,145.

**61. (P) ¿syncFallbackEnCurso?**  
R: Evita reentrada del fallback L250-255.

**62. (P) ¿Exactly-once?**  
R: No garantizado.

**63. (A) ¿At-least-once?**  
R: Puede reenviar tras fallos parciales.

**64. (A) ¿Idempotencia?**  
R: JSONPlaceholder no la demuestra.

**65. (A) ¿Varias pestañas?**  
R: Flags solo por página; riesgo residual de solape.

## Bloque UI / Pages / demos (66–72)

**66. (P) ¿IDs del formulario?**  
R: form-incidencia, titulo, descripcion, btn-enviar.

**67. (P) ¿Qué hace Eliminar enviados?**  
R: Borra solo sincronizado L343-354.

**68. (P) ¿Manifest start_url/scope?**  
R: ./index.html y ./.

**69. (P) ¿Cómo corrés el proyecto?**  
R: py -m http.server 5500 → localhost:5500.

**70. (I) ¿file://?**  
R: No; SW y APIs fallan o limitan.

**71. (P) Remoto Git.**  
R: https://github.com/M4ltin12/pwa-outbox-practica.git (inspeccionado).

**72. (A) ¿Pages URL?**  
R: Confirmar en Settings; no afirmar sin abrirla.

---

# Apéndice B — Recorridos físicos express (Ctrl+F)

### Offline → pendiente → sync
1. index.html L28 form  
2. app.js L403 submit  
3. L416 procesarEnvioReporte  
4. L160 fetch  
5. L185-190 fallo  
6. L204 guardarRegistro  
7. db-helper.js L42 → L64 oncomplete  
8. app.js L222 registrarSyncReportes  
9. L138 sync.register  
10. sw.js L162 sync  
11. L93 sincronizarPendientesSW  
12. L123 actualizarEstadoRegistro  
13. L80 postMessage  
14. app.js L392 listener → L398 render  

### Fallback
1. L14 soportaBackgroundSync  
2. L18 debeUsarFallbackUI  
3. L435 online  
4. L242 sincronizarPendientesFallback  
5. L286 actualizarEstadoRegistro  
6. L319 render  

---

# Apéndice C — Conteos y validación final

| Métrica | Valor |
|---|---|
| Capítulos principales | 35 |
| Diagramas Mermaid (cuerpo) | 20 |
| Preguntas numeradas con defensa | 72 |
| Archivo creado | DEFENSA_OUTBOX.md |
| Código de producción modificado | Ninguno |
| Remoto Git verificado | https://github.com/M4ltin12/pwa-outbox-practica.git |
| docs/AGENTS/README en workspace | Ausentes al inspeccionar |
| URL Pages | No verificada en esta sesión |

### Limitaciones / inconsistencias detectadas (sin corregir)

1. Estrategia POST-then-persist: si HTTP OK y falla IndexedDB, hay desfase posible.  
2. Flags de fallback solo viven en el contexto de página (no coordinan multi-pestaña ni con SW).  
3. `Promise.all` en purga no es transacción atómica única.  
4. No hay `.nojekyll` en el árbol actual (puede o no importar según contenido).  
5. Docs académicos del kit no están en el repo actual; esta guía se basó en el código fuente presente.

