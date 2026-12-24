# Solución de problemas

El 90 % de los problemas se ven de un vistazo en el **panel** y en `bot.log`. Aquí tienes las
comprobaciones básicas y una tabla con los errores más comunes.

---

## Lo primero: mira el panel

Abre el acceso directo **Telegram Bot**. Muestra dos líneas:

| Línea | Valor | Significado |
|---|---|---|
| Bot | `RUNNING (pid)` | El bot está vivo. |
| Bot | `STOPPED` | El bot no está corriendo. Pulsa **Arrancar**. |
| Motor | `motor v2: OK` | El shim y su motor responden (modo v2). |
| Motor | `motor v2: parado` | Pulsa **Arrancar**; si no arranca, revisa `oc_shim.log`. |
| Motor | `motor v1 (WSL): OK` | El motor de WSL responde (modo v1). |
| Motor | `motor v1 (WSL): parado` | Arranca OpenCode en WSL (ver abajo). |

Si el bot está `RUNNING` y el motor `OK`, pero Telegram no responde, pasa a
[leer los logs](#leer-los-logs).

---

## Leer los logs

El bot escribe en `bot.log` (en la carpeta del bot). Para ver lo último desde PowerShell:

```powershell
Get-Content 'C:\Bot\bot.log' -Tail 40
```

Sustituye `C:\Bot` por tu carpeta. Los errores aparecen con `[ERROR]` y las líneas normales con
`[INFO]`. Las líneas de trabajo periódico (`Running job ... executed successfully`) se pueden
ignorar.

Si el motor no arranca, mira también `oc_shim.log`:

```powershell
Get-Content 'C:\Bot\oc_shim.log' -Tail 40
```

Y puedes comprobar el motor a mano (modo v2) en el navegador o con PowerShell:

```powershell
Invoke-WebRequest http://127.0.0.1:4095/health | Select-Object -ExpandProperty Content
# {"shim": "ok", "engine": "ok", "engine_url": "http://127.0.0.1:4098"}
```

---

## Errores comunes

### El bot no responde y en `bot.log` sale `All connection attempts failed`

El bot no encuentra el motor (o el shim). **Pulsa Arrancar en el panel.**

- Modo v2: el panel arranca el shim (4095) y este su motor (4098). Si el motor no arranca,
  `oc_shim.log` dirá por qué (normalmente no encuentra `opencode-cli.exe`).
- Modo v1: arranca OpenCode en WSL con `opencode serve --port 4096 --hostname 0.0.0.0`.

### `409 Conflict: terminated by other getUpdates request`

Hay **dos copias del bot** con el mismo token, en este PC o en otro. Telegram solo permite una.

- Cierra la otra instancia (otro panel en otro PC, o un `python bot.py` olvidado).
- O crea un bot nuevo en @BotFather para el otro sitio.

El panel nuevo ya detecta instancias duplicadas al pulsar Arrancar y cierra las sobrantes.

### "No encuentro opencode-cli.exe" / no hay motor v2

- Instala la app de escritorio de OpenCode (https://opencode.ai), ábrela una vez y vuelve a
  ejecutar `instalar.cmd`. **O**
- Si tienes OpenCode en WSL, responde **S** a usar el motor de WSL (modo v1). **O**
- Si lo tienes en una ruta rara, ponla en `.env`:

  ```ini
  OC_ENGINE=C:\ruta\a\opencode-cli.exe
  ```

### `motor v1 (WSL): parado`

El bot no ve el motor en `OPENCODE_URL` (por defecto `http://127.0.0.1:4096`).

1. Comprueba que WSL está arrancado.
2. Dentro de WSL:

   ```bash
   opencode serve --port 4096 --hostname 0.0.0.0
   ```

3. Comprueba desde Windows:

   ```powershell
   Invoke-WebRequest http://127.0.0.1:4096/session -SkipHttpErrorCheck
   ```

   Un `200` o un `401` significa que el motor está escuchando (401 = pide contraseña, es normal).

Si no responde:

- Usa la IP de WSL (`wsl hostname -I`) en `OPENCODE_URL=http://<IP>:4096`.
- O activa el modo espejo de red: en `%USERPROFILE%\.wslconfig` pon
  `[wsl2]` + `networkingMode=mirrored` y reinicia WSL (`wsl --shutdown`).
- Comprueba que el firewall de Windows no bloquea WSL.

### El bot responde con error de proveedor, cuota o "Insufficient balance"

El motor funciona, pero el modelo no responde. No es un fallo del bot:

- Abre la app de OpenCode y comprueba que tu cuenta está autenticada y con saldo.
- Prueba otro modelo con `/model`.
- Si el error menciona un proveedor concreto, cambia a uno de `opencode` u `opencode-go`.

### El bot no responde en un grupo, pero en privado sí

Telegram limita lo que un bot recibe en grupos. Por defecto solo ve comandos, menciones y
respuestas a sus mensajes.

- En **@BotFather** → `/mybots` → tu bot → *Bot Settings* → **Group Privacy** → *Turn off*.
- O hazlo administrador del grupo.
- O menciónalo con `@tu_bot` en el mensaje.

### En `/sesiones` aparece `[solo escritorio]`

Esa sesión existe en la app de escritorio pero el bot no puede abrirla (no la conoce el motor
del bot). Elige otra o escribe `nueva` para crear una.

### El panel se queda unos segundos "congelado" al pulsar Arrancar

Es normal: está esperando a que el motor responda. Vuelve solo en unos segundos. Si tarda más
de 30 s, revisa `oc_shim.log` o prueba a pulsar **Reiniciar**.

### "No pude crear el entorno virtual" durante la instalación

- Revisa que tienes espacio en disco y permisos de escritura en la carpeta.
- Antivirus o políticas de empresa pueden bloquear la creación de `.venv`: prueba en otra
  carpeta (por ejemplo en `C:\Bot`).
- Si el venv quedó a medias de un intento anterior, borra `.venv` y repite `instalar.cmd`.

### Un puerto está ocupado (4095, 4096 o 4098)

Algo quedó corriendo de una ejecución anterior. En el panel pulsa **Parar** y luego
**Arrancar**. Si sigue, abre el Administrador de tareas y termina los procesos `python.exe` u
`opencode-cli.exe` sobrantes, o reinicia el PC. No hay más de una copia del bot corriendo con el
mismo token (ver `409 Conflict`).

### Error de autenticación (401) o "no pude conectar con el motor"

La contraseña del bot no coincide con la del motor.

- Modo v2: deja `OPENCODE_PASS=opencode123` en `.env` y pulsa **Reiniciar** (el panel arranca el
  motor con esa misma contraseña).
- Modo v1: arranca el motor con `export OPENCODE_SERVER_PASSWORD=` igual que `OPENCODE_PASS` en
  `.env`.

### El turno acaba con "Timeout: opencode sin actividad en 600s"

El agente estuvo 10 minutos sin dar señales (ni texto ni herramientas). El bot abortó el turno
para no quedarse colgado. Reintenta o divide la tarea en pasos más pequeños.

### Las capturas de pantalla no llegan como foto

- Necesitas la versión **1.2.0 o superior** (mira `VERSION` en la carpeta del bot).
- Solo se envían las imágenes que devuelve una **herramienta** en su resultado (por ejemplo
  `rust-qa` → `capture_screen`). Si la herramienta no devuelve imagen, no hay foto.
- Tras actualizar, pulsa **Reiniciar** en el panel.

### El bot no arranca en absoluto (panel en STOPPED)

1. Pulsa **Arrancar** y mira el panel: ¿muestra `RUNNING`?
2. Mira el final de `bot.log`. Un error común es `KeyError: 'TELEGRAM_TOKEN'` → falta `.env` o
   el token; vuelve a ejecutar `instalar.cmd`.
3. Comprueba que la carpeta no se ha movido de sitio (el `.venv` tiene rutas absolutas). Si la
   moviste, ejecuta `instalar.cmd` otra vez desde la nueva ubicación.

---

## Empezar de cero sin perder OpenCode

Si el bot se ha quedado raro, puedes resetear solo su lado. Para el bot en el panel y borra en la
carpeta del bot:

- `sessions.json` (se olvida qué sesión usa cada chat)
- `models.json` (vuelve al modelo por defecto)
- `archived_sessions.json`
- `bot.log`, `oc_shim.log` (opcional, para limpiar)

No borres `.venv` salvo que quieras reinstalar dependencias, ni `.env` salvo que quieras volver
a poner el token. Después pulsa **Arrancar**.

Tus sesiones e historial de OpenCode no se tocan: viven en la base de datos de la app.

---

## ¿Sigues atascado?

Abre un issue en
[github.com/rortizrojo/telegram-opencode-bot/issues](https://github.com/rortizrojo/telegram-opencode-bot/issues)
con:

- Versión (`VERSION` en la carpeta del bot).
- Modo (`v2` o `v1`) y lo que dice el panel.
- Las últimas ~30 líneas de `bot.log` (y `oc_shim.log` si es problema de motor).
- Qué estabas haciendo cuando falló.

**Nunca pegues tu token, contraseñas ni claves de API.** Si aparece en un log, bórralo antes de
publicarlo.
