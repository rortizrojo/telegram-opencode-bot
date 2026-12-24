# Configuración

Casi todo está en un único fichero: **`.env`**, en la misma carpeta del bot. El instalador lo
crea por ti; esta página es para cuando quieras entenderlo o retocarlo.

> Para cambiar algo: pulsa **Parar** en el panel, edita `.env` con el Bloc de notas, guarda y
> pulsa **Arrancar** (o **Reiniciar**). Los cambios se leen al arrancar.

---

## Ejemplo de `.env`

```ini
# Configuracion del bot. NO compartas este fichero.
MODO=v2
TELEGRAM_TOKEN=123456789:AAHxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
OPENCODE_URL=http://127.0.0.1:4095
OPENCODE_USER=opencode
OPENCODE_PASS=opencode123

# --- Solo si usas el motor de WSL (MODO=v1) ---
# WSL_DISTRO=Ubuntu
# WSL_CMD=opencode serve --port 4096 --hostname 0.0.0.0

# --- Opcionales ---
# OC_ENGINE=C:\ruta\a\opencode-cli.exe
# OC_DIR=C:\Users\tu_usuario\proyectos
```

De base solo necesitas `TELEGRAM_TOKEN`. Todo lo demás tiene valores por defecto.

---

## Variables

### Básicas

| Variable | Obligatoria | Por defecto | Para qué |
|---|---|---|---|
| `TELEGRAM_TOKEN` | Sí | — | Token de @BotFather. **No lo compartas.** |
| `MODO` | No | `v2` | `v2`: shim + motor v2 de la app. `v1`: habla directo con un motor v1 (WSL o propio). |
| `OPENCODE_URL` | No | `http://127.0.0.1:4095` | A donde apunta el bot. En v2 es el shim (4095); en v1 es el motor (`http://127.0.0.1:4096`). |
| `OPENCODE_USER` | No | `opencode` | Usuario del Basic Auth hacia el motor. |
| `OPENCODE_PASS` | No | `opencode123` | Contraseña del Basic Auth. En modo v2 el panel la pasa al shim/motor como `OC_V2_PASS`. |

### Rutas (modo v2)

| Variable | Por defecto | Para qué |
|---|---|---|
| `OC_DIR` | `%USERPROFILE%\OneDrive\Documentos\Default Project` si existe; si no, `%USERPROFILE%` | Carpeta de trabajo de las sesiones nuevas que crea el bot. |
| `OC_ENGINE` | detección automática | Ruta explícita a `opencode-cli.exe`. Solo hace falta si no lo encuentra. |

Orden en que se busca `opencode-cli.exe`:

1. `OC_ENGINE` (si existe).
2. La versión más nueva en `%APPDATA%\ai.opencode.desktop\cli\<versión>\opencode-cli.exe`.
3. El que trae la app: `%LOCALAPPDATA%\Programs\@opencode-aidesktop\resources\opencode-cli.exe`.
4. `opencode-cli` en el `PATH`.

### Solo modo v1 (WSL o motor propio)

| Variable | Ejemplo | Para qué |
|---|---|---|
| `WSL_DISTRO` | `Ubuntu` | Distro de WSL donde está OpenCode (se usa con `wsl -d`). |
| `WSL_CMD` | `opencode serve --port 4096 --hostname 0.0.0.0` | Comando que el panel ejecuta en WSL para arrancar el motor. Si está vacío, el panel no puede arrancarlo solo. |

### Avanzadas

| Variable | Por defecto | Para qué |
|---|---|---|
| `OC_NO_ENGINE` | (vacío) | `1` = el shim no gestiona el motor (usa uno que ya tengas en `OC_V2_URL`). |
| `OC_V2_URL` | `http://127.0.0.1:4098` | URL del motor v2 a la que se conecta el shim. |
| `OC_V2_PORT` | `4098` | Puerto en el que el shim arranca su motor v2. |
| `OC_SHIM_PORT` | `4095` | Puerto del shim. |
| `OC_V2_PASS` | `opencode123` | Contraseña del motor v2. El panel lo rellena con `OPENCODE_PASS`. |
| `OPENCODE_DB` | `%USERPROFILE%\.local\share\opencode\opencode.db` | Base de datos de OpenCode; el bot la lee (solo lectura) para títulos y sesiones solo-escritorio. |

---

## Puertos

| Puerto | Quién escucha | Para qué |
|---|---|---|
| `4095` | `oc_shim.py` | API v1 que habla el bot (solo modo v2). |
| `4098` | motor v2 (`opencode-cli serve`) | Motor que arranca y vigila el shim (modo v2). |
| `4096` | motor v1 (`opencode serve`) | Modo v1 (WSL o local). |
| `28894` | servicio de la app de escritorio | No lo usa el bot; lo abre la app de OpenCode. |

Si algo falla con "puerto en uso" o el panel no arranca, mira
[PROBLEMAS.md](PROBLEMAS.md).

---

## Modelo y agente

- **Modelo por chat**: se guarda en `models.json` (clave = `chat_id`). Si un chat no tiene
  entrada, el bot usa `opencode/big-pickle`. Se cambia con `/model`.
- **Agente por sesión**: vive en OpenCode, no en el bot. Se cambia con `/agente` y lo comparten
  el bot y la app de escritorio.

### Ficheros de estado que crea el bot

| Fichero | Qué guarda |
|---|---|
| `sessions.json` | Qué sesión usa cada chat (`chat_id → session_id`). |
| `models.json` | Qué modelo usa cada chat. |
| `turn_owner.json` | Último chat que lanzó un turno de cada sesión. |
| `archived_sessions.json` | Sesiones ocultas de `/sesiones`. |
| `delivered_finals.json` | Mensajes ya entregados, para no repetirlos tras reiniciar. |
| `all_sessions_cache.json` | Última lista de sesiones para `/archivar` y `/desarchivar`. |
| `attachments/` | Fotos y documentos que envías por Telegram. |
| `bot.log` | Log del bot, rota cada 5 MB (guarda `bot.log.1` … `.5`). |
| `oc_shim.log` | Log del shim/motor. |
| `bot.pid` / `oc_shim.pid` | PIDs para el panel. |

Puedes borrar `sessions.json`, `models.json` y `archived_sessions.json` sin perder nada de
OpenCode: solo se resetean los mapeos del bot (cada chat volvería a empezar de cero en el
siguiente mensaje). **No borres `.env`** salvo que quieras reconfigurar el token.

---

## Contraseña local (`OPENCODE_PASS`)

Es la contraseña del motor local que arranca el shim (por defecto `opencode123`, documentada en
`.env.example`). En modo v2 el panel:

- arranca el motor con `OPENCODE_SERVER_PASSWORD = OPENCODE_PASS`;
- se conecta con `OPENCODE_USER:OPENCODE_PASS`.

Si cambias `OPENCODE_PASS` en `.env`, el bot y el motor que levanta el panel quedan
sincronizados solos. En **modo v1** el motor lo arrancas tú (en WSL o a mano): si cambias la
contraseña, arranca el motor con la misma variable:

```bash
export OPENCODE_SERVER_PASSWORD=tu_password
opencode serve --port 4096 --hostname 0.0.0.0
```

No es un secreto que proteja nada fuera de tu PC, pero no hace falta publicarlo.
