# Arquitectura

Esta página es para quien quiera entender cómo funciona por dentro o tocar el código. Si solo
quieres usar el bot, con [USO.md](USO.md) tienes bastante.

---

## Piezas

| Fichero | Qué es |
|---|---|
| `bot.py` | El bot de Telegram (python-telegram-bot). Habla con la API "v1" de OpenCode. |
| `oc_shim.py` | Traductor **v1 → v2**: expone la API v1 en `127.0.0.1:4095` y la pasa a la API v2 del motor; además arranca y vigila su propio motor v2. |
| `control.py` | Panel en Tkinter: Arrancar / Parar / Reiniciar, estado del bot y del motor. |
| `instalar.ps1` / `instalar.cmd` | Instalador (Python, `.venv`, dependencias, motor, token, acceso directo). |
| `desinstalar.ps1` / `desinstalar.cmd` | Quita procesos, `.venv` y acceso directo. |

El bot está escrito contra la API **v1** (`/session`, `/question`, `/permission`, `/provider`).
El motor **v2** no sirve esas rutas (devuelve la página web del escritorio). En vez de reescribir
el bot, el shim traduce cada llamada.

---

## Modo v2 (app de escritorio)

Por defecto, cuando existe `opencode-cli.exe`.

```
Telegram
   │  getUpdates / sendMessage
   ▼
 bot.py  ──(API v1)──►  oc_shim.py  :4095
                          │
                          ├─(API v2 /api/*)──►  motor v2  :4098   (hijo del shim)
                          │                         │
                          │                         ▼
                          │                  %USERPROFILE%\.local\share\opencode\opencode.db
                          │                         ▲
                          │                         │
                          └────────────────────  app de escritorio
```

- El shim arranca el motor en `127.0.0.1:4098` con `OPENCODE_SERVER_PASSWORD=OC_V2_PASS` y lo
  vigila cada 20 s (si se cae, lo relanza).
- El bot y la app comparten la **misma base de datos** (`session_v2` / `session_message`), por
  eso las sesiones y el contexto son los mismos y el bot funciona con la app cerrada.
- La app usa su propio servicio (`:28894`); no interfiere.

## Modo v1 (WSL o motor propio)

```
Telegram → bot.py ──(API v1)──► motor v1 :4096 (opencode serve en WSL o local)
```

- No hay shim: la API v1 es la nativa de ese motor.
- El panel comprueba `OPENCODE_URL/session` (un 401 también cuenta como "arriba") y, si está
  configurado `WSL_CMD`, lanza `opencode serve` dentro de WSL con `wsl -d WSL_DISTRO`.
- No hay sesiones compartidas con la app (en ese PC no existe).

---

## La API que emula el shim

| Ruta (v1) | Qué hace contra el motor v2 |
|---|---|
| `GET /health` | `GET /api/session` → `{"shim","engine","engine_url"}` |
| `GET /session` | `GET /api/session` → sesiones mapeadas |
| `POST /session` | `POST /api/session` con `title` y `location.directory` |
| `GET /session/{id}` | `GET /api/session/{id}` (incluye `agent` y `model`) |
| `GET /session/{id}/message` | `GET /api/session/{id}/message` y lo invierte (v2 llega al revés) |
| `POST /session/{id}/message` | **primero** `POST /api/session/{id}/model`, **luego** `POST /api/session/{id}/prompt` |
| `POST /session/{id}/abort` | `POST /api/session/{id}/interrupt` |
| `GET /provider` | `GET /api/model`, agrupado por proveedor |
| `GET /agent` | `GET /api/agent` (lista de agentes: `id`, `name`, `mode`, `hidden`, `description`) |
| `GET /session/{id}/agent` | `GET /api/session/{id}` → `{"agent": ...}` |
| `POST /session/{id}/agent` | `POST /api/session/{id}/agent` con `{"agent": id}` → 204 |
| `GET /question` | formularios pendientes de las sesiones activas (últimos 5 min) |
| `GET /api/session/{id}/question` | `GET /api/session/{id}/form` |
| `POST /question/{qid}/reply` | `POST /api/session/{id}/form/{fid}/reply` con `{"answer": {"q0": "..."}}` |
| `GET /permission` | `GET /api/permission/request` |
| `POST /permission/{rid}/reply` | `POST /api/session/{sid}/permission/{rid}/reply` |

### Por qué dos pasos para el modelo

Si se manda `model` en el cuerpo del prompt v2, el motor responde `402 Insufficient balance`.
La secuencia que funciona es fijar el modelo en la sesión (`POST /api/session/{id}/model`) y
enviar el prompt solo con `{"text": "..."}`. El shim lo hace así.

### Mapeo de mensajes v2 → v1

- Los mensajes v2 tienen `type`: `user`, `assistant`, `idle`, `system`, `synthetic`,
  `model-switched`. El shim convierte `user` y `assistant` en `{info, parts[]}` y descarta el
  resto (el bot los ignora).
- `content[]` del assistant → `parts[]`:
  - `text` → `{type:"text"}`; `reasoning` → `{type:"reasoning"}` (el bot no lo muestra).
  - `tool` → `{type:"tool", tool, callID, state}`. Nombres: `shell`→`bash`, `patch`→`edit`,
    y las rutas `path` → `filePath`. La salida está en `state.content` (texto), no en
    `state.output`.
  - Si `state.content` trae un `{type:"file", uri:"data:image/...;base64,..."}`, el shim lo
    pasa como `state.images = [{mime, uri}]`. El bot las envía como foto.
- Los errores v2 (`{type, message, status}`) se convierten a `{name, data:{message}}` de v1;
  los de aborto se llaman `MessageAbortedError`.

---

## Flujo de un mensaje (modo v2)

1. Llega un update de Telegram → `recibir_mensaje`.
2. Si no hay sesión para ese `chat_id`, se crea (`POST /session`).
3. Se cancela la tarea anterior de ese chat y se crea una nueva (`active_tasks[chat_id]`).
4. `_process_opencode_message`:
   - lee los mensajes actuales para saber qué es nuevo;
   - si la sesión quedó con un turno a medias, manda `abort`;
   - envía `Pensando...` y `POST /session/{id}/message` con el modelo del chat;
   - cada 3 s consulta mensajes y permisos/preguntas; cuando el assistant termina (`finish=stop`)
     sin error, borra `Pensando...` y entrega la respuesta.
5. En paralelo, `_mirror_session_messages` (cada 3 s) detecta mensajes nuevos de la sesión
   escritos desde la app (o mientras el bot no era el dueño del turno) y los reenvía al chat,
   incluidos tools y capturas.
6. Los botones (permisos, preguntas, modelos, agentes, "Ver detalle") son `callback_query`
   manejados por sus handlers.

### Concurrencia

- `active_tasks` es un dict por `chat_id`: varios chats pueden tener turnos a la vez.
- Cada chat tiene su sesión (`sessions.json`), su modelo (`models.json`) y su agente (en la
  sesión de OpenCode).
- `turn_owner.json` guarda qué chat lanzó el último turno de cada sesión; si una sesión se
  comparte entre chats, el mirror solo entrega al dueño.
- `_mirror_lock` protege los sets de deduplicación (`shown_final_ids`, `_sent_images`).

---

## Base de datos

`%USERPROFILE%\.local\share\opencode\opencode.db` (SQLite, lectura por parte del bot):

- `session_v2` / `session_message`: las que usa el motor v2 y la app.
- El bot la consulta en solo lectura para completar títulos, fechas y agente en `/sesiones`
  (`_read_v2_sessions`), y para listar sesiones `[solo escritorio]`.

Las tablas antiguas `session` / `message` son del motor v1 y no se usan en modo v2.

---

## Registro y ficheros

| Fichero | Genera | Rotación |
|---|---|---|
| `bot.log` | bot.py | 5 MB × 5 ficheros |
| `oc_shim.log` | oc_shim.py | sin rotación |
| `*.pid` | bot/shim | se escriben al arrancar |

---

## Desarrollo

### Ejecutar a mano

```powershell
# modo v2: arranca el shim (que a su vez arranca el motor en 4098)
python oc_shim.py
# en otra terminal
python bot.py
```

Variables más útiles para probar (ver [CONFIGURACION.md](CONFIGURACION.md)):

- `OC_SHIM_PORT`, `OC_V2_PORT`, `OC_V2_URL`, `OC_V2_PASS`
- `OC_ENGINE`, `OC_DIR`, `OC_NO_ENGINE=1`
- `OPENCODE_DB`

### Qué comprobar antes de subir un cambio

- `python -c "import ast; ast.parse(open('bot.py',encoding='utf-8').read())"` (y `oc_shim.py`,
  `control.py`).
- En el shim: `Invoke-WebRequest http://127.0.0.1:4095/health`.
- Una prueba real en Telegram: mensaje normal, `/model`, `/agente`, `/sesiones`, `/parar` y
  (si se toca) una tool con captura.
- El instalador en una carpeta temporal limpia (`instalar.ps1 -SinPausa`) con un `.env` de
  prueba.

### Publicar una versión

El repo contiene la carpeta del bot. Flujo usado en este proyecto:

1. Haz los cambios en `C:\Users\rorti\telegram-opencode` (copia de trabajo) y pruébalos.
2. Cópialos a la copia del repo: `bot.py`, `oc_shim.py`, `control.py`.
3. Actualiza `VERSION` (semver: minor para funcionalidad nueva, patch para arreglos),
   `CHANGELOG.md` y, si toca, `README.md` / `docs/`.
4. `git add -A && git commit -m "..." && git push`
5. Genera el ZIP (sin `.git` ni `.env`), crea la release en GitHub y sube el ZIP como asset.

> El ZIP **nunca** debe incluir `.env`, `.venv/`, `*.log`, `sessions.json` ni ningún otro
> fichero local. El `.gitignore` lo cubre; revísalo antes de publicar.
