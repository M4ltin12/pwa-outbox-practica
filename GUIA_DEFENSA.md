# Guía de defensa oral — PWA Outbox (Reportes de campo)

Documento **corto** para ensayar. Para profundidad y más preguntas: `DEFENSA_OUTBOX.md`.

Enfoque: **quién envía / quién recibe / qué dices / qué señalas**.

---

## 0. Frase central (si te cortan, vuelve aquí)

> Si el POST falla, no pierdo el reporte: lo guardo en IndexedDB como `pendiente` y lo reenvío cuando haya conexión (Background Sync o fallback).

---

## 1. Guion de 5 minutos

| Tiempo | Qué haces | Qué dices | Qué señalas |
|---|---|---|---|
| 0:00–0:35 | Muestra la UI | «PWA de incidencias offline. Patrón Outbox. Vanilla JS con promesas, sin async/await.» | Formulario + badge + lista |
| 0:35–1:25 | Application → IndexedDB | «BD `pwa-outbox-db`, store `transacciones_pendientes`. Confirmo escrituras en `tx.oncomplete`.» | `abrirDB`, `guardarRegistro`, `actualizarEstadoRegistro` |
| 1:25–2:25 | Demo offline | «`procesarEnvioReporte` normaliza HTTP y luego guarda. Error de BD ≠ offline.» | `app.js` ~154–239 |
| 2:25–3:45 | `sw.js` | «Registro `sync-reportes`. El SW recibe el evento `sync`, reenvía con `waitUntil` y avisa con `postMessage`.» | listener `sync` + `notificarClientesActualizacion` |
| 3:45–4:30 | Fallback | «Sin SyncManager o si falla register → `sincronizarPendientesFallback` en `online`.» | `debeUsarFallbackUI` |
| 4:30–5:00 | Limitaciones | «JSONPlaceholder simula. Sync no garantiza hora. Offline DevTools puede no cortar al SW.» | — |

---

## 2. Quién envía / quién recibe (mapa rápido)

| Acción | Emisor | Receptor | Canal |
|---|---|---|---|
| Clic Guardar | Usuario | `app.js` | DOM `submit` |
| POST primer intento | `app.js` | JSONPlaceholder | `fetch` |
| Guardar registro | `app.js` / `sw.js` | IndexedDB | `db-helper.js` |
| `sync.register('sync-reportes')` | `app.js` | **SyncManager (navegador)** | agenda trabajo |
| Evento `sync` | Navegador | **`sw.js`** | `addEventListener('sync')` |
| Reenvío POST | `sw.js` (o fallback `app.js`) | JSONPlaceholder | `fetch` |
| Aviso UI | `sw.js` | `app.js` | `postMessage` → `message` |
| Evento `online` (fallback) | Navegador | `window` → `app.js` | listener `online` |

**Respuesta clave:** el tag `sync-reportes` lo **registra** la página ante SyncManager; lo **ejecuta** el Service Worker cuando el navegador dispara `sync`.

---

## 3. Diagramas de secuencia (defensa)

### 3.1 Online — éxito a la primera

```mermaid
sequenceDiagram
  autonumber
  actor U as Usuario
  participant APP as app.js
  participant API as JSONPlaceholder
  participant IDB as IndexedDB
  participant SW as sw.js

  U->>APP: Guardar reporte
  APP->>API: POST title body
  API-->>APP: HTTP 2xx
  Note over APP: exitoHttp true
  APP->>IDB: guardarRegistro sincronizado
  IDB-->>APP: id en tx.oncomplete
  APP->>APP: renderizarColaOutbox
  Note over SW: No participa
```

### 3.2 Offline — pendiente + registrar Sync

```mermaid
sequenceDiagram
  autonumber
  actor U as Usuario
  participant APP as app.js
  participant API as JSONPlaceholder
  participant IDB as IndexedDB
  participant SM as SyncManager
  participant SW as sw.js

  U->>APP: Guardar sin red
  APP->>API: POST
  API-->>APP: error de red
  Note over APP: exitoHttp false
  APP->>IDB: guardarRegistro pendiente
  IDB-->>APP: id confirmado
  APP->>SM: sync.register sync-reportes
  SM-->>APP: trabajo agendado
  Note over SW: Todavia no corre el sync
  APP->>APP: lista muestra Pendiente
```

### 3.3 Vuelve la red — SW + postMessage

```mermaid
sequenceDiagram
  autonumber
  participant SM as SyncManager
  participant SW as sw.js
  participant IDB as IndexedDB
  participant API as JSONPlaceholder
  participant APP as app.js

  SM->>SW: evento sync tag sync-reportes
  SW->>SW: waitUntil sincronizarPendientesSW
  SW->>IDB: obtenerTodosLosRegistros
  IDB-->>SW: registros
  SW->>SW: filter pendiente
  loop Cada pendiente
    SW->>API: POST
    alt HTTP ok
      API-->>SW: 2xx
      SW->>IDB: actualizarEstadoRegistro sincronizado
    else falla
      API-->>SW: error
      Note over SW: se conserva pendiente
    end
  end
  SW->>APP: postMessage OUTBOX_SINCRONIZADO
  APP->>IDB: releer registros
  APP->>APP: renderizarColaOutbox
```

### 3.4 Fallback sin SyncManager / register falló

```mermaid
sequenceDiagram
  autonumber
  participant WIN as window
  participant APP as app.js
  participant IDB as IndexedDB
  participant API as JSONPlaceholder
  participant SW as sw.js

  Note over APP: forzarFallbackOutbox o sin SyncManager
  WIN->>APP: evento online
  APP->>APP: debeUsarFallbackUI true
  APP->>APP: sincronizarPendientesFallback
  APP->>IDB: leer pendientes
  APP->>API: POST
  API-->>APP: ok
  APP->>IDB: estado sincronizado
  APP->>APP: repinta lista
  Note over SW: No reenvia a la vez
```

### 3.5 postMessage (zoom)

```mermaid
sequenceDiagram
  autonumber
  participant SW as sw.js
  participant CL as clients.matchAll
  participant APP as app.js

  SW->>CL: matchAll type window
  CL-->>SW: lista de clientes
  SW->>APP: postMessage tipo OUTBOX_SINCRONIZADO
  Note over APP: listener message
  APP->>APP: renderizarColaOutbox
  Note over SW,APP: SW no toca el DOM
```

---

## 4. Recorridos Ctrl+F (ensaya con el editor abierto)

### A) Offline → Sync (camino principal)

1. `index.html` → `#form-incidencia`
2. `app.js` → `addEventListener('submit'` (línea ~403)
3. `procesarEnvioReporte` (~154)
4. `fetch` + `exitoHttp` (~160–191)
5. `guardarRegistro` → `db-helper.js` (~42) → `tx.oncomplete` (~64)
6. `registrarSyncReportes` (~121) → `sync.register(TAG_SYNC)` (~138)
7. `sw.js` → `addEventListener('sync'` (~162)
8. `sincronizarPendientesSW` (~93)
9. `notificarClientesActualizacion` (~80)
10. `app.js` → `addEventListener('message'` (~392)

### B) Fallback

1. `soportaBackgroundSync` / `debeUsarFallbackUI` (~14–23)
2. Si register falla → `forzarFallbackOutbox = true` (~145)
3. `window` `online` (~435)
4. `sincronizarPendientesFallback` (~242)
5. Repinta con `renderizarColaOutbox` (sin esperar postMessage)

### C) Tema 5.1 IndexedDB

1. Application → `pwa-outbox-db` → `transacciones_pendientes`
2. `abrirDB` → `onupgradeneeded` crea store (`db-helper.js` 5–18)
3. `guardarRegistro` → ID en `onsuccess`, resolve en `oncomplete` (50–70)
4. `actualizarEstadoRegistro` → `get` + `put` en `readwrite` (184–210)

---

## 5. Funciones que debes localizar en 5 segundos

| Función | Archivo | Líneas aprox. |
|---|---|---|
| `abrirDB` | `db-helper.js` | 5–40 |
| `guardarRegistro` | `db-helper.js` | 42–92 |
| `obtenerTodosLosRegistros` | `db-helper.js` | 94–143 |
| `eliminarRegistro` | `db-helper.js` | 145–182 |
| `actualizarEstadoRegistro` | `db-helper.js` | 184–249 |
| `procesarEnvioReporte` | `app.js` | 154–240 |
| `registrarSyncReportes` | `app.js` | 121–152 |
| `sincronizarPendientesFallback` | `app.js` | 242–338 |
| `renderizarColaOutbox` | `app.js` | 70–119 |
| `purgarSincronizados` | `app.js` | 340–367 |
| `sincronizarPendientesSW` | `sw.js` | 93–160 |
| `notificarClientesActualizacion` | `sw.js` | 80–91 |

---

## 6. Preguntas del profesor (las que más duelen)

Formato: respuesta corta → detalle → repregunta.

### P1. ¿Por qué `tx.oncomplete` y no `req.onsuccess`?
**Corta:** `onsuccess` confirma la request; `oncomplete` confirma la transacción.
**Detalle:** En `guardarRegistro` el ID se captura en `onsuccess`, pero `resolve` está en `tx.oncomplete`.
**Repregunta:** ¿Podría abortar después de onsuccess? → Sí; por eso no resolvemos antes.
**Señala:** `db-helper.js` 52–70.

### P2. ¿Quién recibe `sync-reportes`?
**Corta:** SyncManager lo agenda; `sw.js` ejecuta el evento `sync`.
**Detalle:** `app.js` llama `registration.sync.register('sync-reportes')`. El SW filtra `event.tag === TAG_SYNC`.
**Repregunta:** ¿app.js recibe el tag? → No. Solo registra.
**Señala:** `app.js` 138; `sw.js` 162–165.

### P3. ¿Qué hace `waitUntil`?
**Corta:** Extiende el ciclo de vida del evento hasta que termine la promesa.
**Detalle:** Sin él, el navegador puede matar el SW a mitad del reenvío.
**Repregunta:** ¿Bloquea toda la UI? → No. Habla con el ciclo de vida del SW.
**Señala:** `sw.js` 166–174.

### P4. ¿Quién recibe el `postMessage`?
**Corta:** La pestaña (`app.js` listener `message`).
**Detalle:** SW → `clients.matchAll` → `cliente.postMessage({ tipo: 'OUTBOX_SINCRONIZADO' })`.
**Repregunta:** ¿El SW pinta el DOM? → No. Solo avisa; la página relee IndexedDB.
**Señala:** `sw.js` 80–90; `app.js` 392–399.

### P5. ¿Y si la pestaña está cerrada?
**Corta:** El SW igual puede actualizar IndexedDB; el mensaje no tiene receptor.
**Detalle:** Al reabrir, `renderizarColaOutbox` / arranque lee el estado ya sincronizado.
**Repregunta:** ¿Siempre corre con navegador cerrado? → No está garantizado.
**Señala:** `recuperarPendientesAlIniciar` `app.js` 452–480.

### P6. ¿Qué es el fallback?
**Corta:** La página reenvía pendientes si no hay Sync o falla `register`.
**Detalle:** `debeUsarFallbackUI` + evento `online` + `sincronizarPendientesFallback`.
**Repregunta:** ¿Por qué no siempre? → Evitar doble POST con el SW.
**Señala:** `app.js` 18–23, 242–248, 435–442.

### P7. ¿Cómo separas error HTTP de error IndexedDB?
**Corta:** Primero normalizo `exitoHttp`; luego `guardarRegistro`; el `.catch` de BD es aparte.
**Detalle:** Un catch amplio al final del fetch confundiría fallos de BD con offline.
**Repregunta:** ¿POST OK y falla IDB? → Mensaje «No se pudo guardar»; no digas que es offline.
**Señala:** `app.js` 165–235.

### P8. ¿Por qué IndexedDB y no localStorage?
**Corta:** Estructurado, asíncrono, usable desde el Service Worker.
**Repregunta:** ¿El SW ve localStorage? → No.

### P9. ¿Para qué `importScripts('./db-helper.js')`?
**Corta:** El SW clásico no tiene `<script>`; carga el mismo helper en su contexto.
**Repregunta:** ¿Comparten variables? → No. Comparten origen/IndexedDB, no memoria.
**Señala:** `sw.js` 1.

### P10. ¿`Promise.all` es atómico?
**Corta:** No. Espera varias promesas; no es una sola transacción IndexedDB.
**Detalle:** En sync, cada pendiente tiene su propio catch; fallos parciales no borran los OK.
**Señala:** `sw.js` 108–157; purga `app.js` 352–356.

### P11. ¿El servidor guardó el reporte?
**Corta:** No. JSONPlaceholder simula. La verdad local está en IndexedDB.
**Estado `sincronizado`:** HTTP OK + registro local actualizado, no “persistió en producción”.

### P12. ¿Por qué `register('./sw.js')` y no `'/sw.js'`?
**Corta:** GitHub Pages vive en subdirectorio; la ruta absoluta rompería el scope.
**Señala:** `app.js` 376; `manifest.json` `start_url` / `scope` `./`.

### P13. ¿Se cachean los POST?
**Corta:** No. El `fetch` del SW solo intercepta GET.
**Señala:** `sw.js` 56–58.

### P14. ¿Qué hace la purga?
**Corta:** Solo elimina `sincronizado`. Los `pendiente` se quedan.
**Señala:** `purgarSincronizados` filtro línea ~343.

### P15. ¿Exactly-once?
**Corta:** No lo garantizo. Es at-least-once posible; haría falta idempotencia en servidor.
**Honestidad:** si HTTP OK y falla `actualizarEstadoRegistro`, puede reenviar.

---

## 7. Demo en vivo (checklist)

Hazla 3 veces antes de la defensa.

| # | Acción | Debes ver |
|---|---|---|
| 1 | `py -m http.server 5500` → Chrome | App carga |
| 2 | Guardar online | **Sincronizado** + Network POST 2xx |
| 3 | Application → IndexedDB | Registro con campos |
| 4 | Network Offline + 2 reportes | **Pendiente** |
| 5 | Recargar offline | UI + datos siguen |
| 6 | Cache Storage `static-outbox-v3` | App Shell |
| 7 | Volver online | Pendientes → sincronizado |
| 8 | Consola / message | `OUTBOX_SINCRONIZADO` si SW avisó |
| 9 | Eliminar enviados | Solo quita sincronizados |

**Si Sync no dispara en clase:** muestra el pendiente, explica `sync.register` + fallback. No inventes que “ya sincronizó en background”.

---

## 8. Plan B si algo falla en vivo

| Problema | Qué haces |
|---|---|
| IndexedDB vacío | Guarda un reporte y refresca Application |
| SW no aparece | Confirma `http://localhost:5500/`, no `file://` |
| Diseño viejo | Ctrl+Shift+R o Unregister SW |
| Sync no corre | Explica fallback; señala pendiente en IDB |
| Nervios | Repite la frase central de la sección 0 |

---

## 9. Hoja de 1 minuto (leer antes de entrar)

1. Outbox = cola durable en IndexedDB.
2. 5.1: `onupgradeneeded` + `tx.oncomplete` + `get`/`put`.
3. 5.2: POST → normalizo HTTP → guardo `sincronizado` o `pendiente`.
4. 5.3: `sync-reportes` → SW `waitUntil` → `postMessage` → UI repinta.
5. Sin Sync → fallback en `online`.
6. Límites: API simulada, Sync no es cron, no exactly-once.

---

## 10. Cómo estudiar (40 min)

1. **10 min:** di el guion sin mirar notas.
2. **15 min:** ejecuta la demo de la sección 7.
3. **10 min:** abre cada función de la sección 5 y di una frase.
4. **5 min:** responde en voz alta P1, P2, P4, P6, P7, P11.

Simulacro sugerido: cierra este archivo y explica la secuencia 3.3 en 30 segundos.
