# Guía de instalación

Esta guía te lleva de cero a tener el bot funcionando en Telegram. Tarda unos 5 minutos y todo
se hace con el ratón; la consola solo aparece para un par de comandos opcionales.

---

## 1. Antes de empezar

Necesitas:

| Cosa | Cómo conseguirlo |
|---|---|
| **Windows 10 u 11** | Es donde corre el bot |
| **Python 3.10 o superior** | El instalador te lo ofrece si falta (con `winget`) |
| **OpenCode** | La app de escritorio (https://opencode.ai) **o** OpenCode dentro de WSL |
| **Un bot de Telegram** | Se crea gratis con **@BotFather** (paso 2) |
| **Cuenta de OpenCode iniciada** | Abre la app una vez y autentica tus proveedores (modelos) |

> Si no tienes la app de escritorio pero sí OpenCode en WSL, salta al
> [apartado 7](#7-si-tu-opencode-está-en-wsl).

---

## 2. Crear el bot en Telegram (@BotFather)

1. Abre Telegram y busca **@BotFather** (tiene la insignia azul de verificado).
2. Envíale `/newbot`.
3. Te pedirá un **nombre** (lo que verás en el perfil, por ejemplo `Mi OpenCode`) y luego un
   **usuario** que debe terminar en `bot` (por ejemplo `mi_open_code_bot`).
4. Al terminar te dará un **token** con este aspecto:

   ```
   123456789:AAHxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   ```

   Cópialo y guárdalo. **Es como la contraseña de tu bot**: no lo compartas ni lo publiques.

> Si pierdes el token, en @BotFather puedes usar `/mybots` → tu bot → *API Token*.

---

## 3. Descargar el proyecto

1. Entra en [Releases](https://github.com/rortizrojo/telegram-opencode-bot/releases/latest).
2. Descarga el fichero `telegram-opencode-bot-vX.Y.Z.zip`.
3. Crea una carpeta fija (por ejemplo `C:\Bot`) y descomprime el ZIP **dentro** de ella.
   Deberías ver `instalar.cmd`, `bot.py`, `oc_shim.py`, `control.py`, etc.

> **No muevas la carpeta después de instalar.** El entorno de Python (`.venv`) guarda la ruta
> absoluta. Si necesitas cambiarla de sitio, vuelve a ejecutar `instalar.cmd` desde la nueva
> ubicación.

---

## 4. Ejecutar el instalador

Doble clic en **`instalar.cmd`**.

> Si Windows SmartScreen muestra un aviso ("Windows protegió tu PC"), pulsa
> **Más información → Ejecutar de todas formas**. Es un script de PowerShell sin firma, por eso
> avisa.

El instalador tiene 6 pasos y te va contando lo que hace:

| Paso | Qué hace |
|---|---|
| 1/6 Python | Busca Python 3.10+. Si no lo encuentra te ofrece instalarlo con `winget`. |
| 2/6 Entorno aislado | Crea `.venv` dentro de la carpeta: no toca el Python del sistema. |
| 3/6 Dependencias | Instala `python-telegram-bot`, `httpx`, `aiohttp` y `python-dotenv`. |
| 4/6 Motor de OpenCode | Busca `opencode-cli.exe` (motor v2). Si no está, busca OpenCode en WSL. |
| 5/6 Token | Te lo pide y lo guarda en `.env`. |
| 6/6 Acceso directo y prueba | Crea el acceso directo **Telegram Bot** en el escritorio y comprueba que el motor arranca. |

Preguntas que te hará:

- **"Pega el token"**: pega el de @BotFather y pulsa Enter.
- **"¿Usar ese motor (modo v1)?"** (solo si no hay app de escritorio y sí OpenCode en WSL):
  responde **S**. Ver [apartado 7](#7-si-tu-opencode-está-en-wsl).
- **"¿Abrir la página de descarga ahora?"** (solo si no encontró ningún motor): si le dices S
  abre https://opencode.ai. Instala la app, ábrela una vez y vuelve a ejecutar `instalar.cmd`.

Al terminar verás:

```
============================================
 Instalacion terminada
============================================

 1. Abre el acceso directo 'Telegram Bot' del escritorio
 2. Pulsa Arrancar
 3. En Telegram, habla con tu bot y envia /start
```

---

## 5. Arrancar el bot

1. Haz doble clic en el acceso directo **Telegram Bot** del escritorio. Se abre un panel
   pequeño con dos líneas de estado:

   - **Bot**: `STOPPED` (rojo) o `RUNNING (pid)` (verde).
   - **Motor**: `motor v2: OK` / `parado` (o `motor v1 (WSL): OK` / `parado`).

2. Pulsa **Arrancar**. El panel levanta primero el motor (si hace falta) y después el bot.
   La primera vez puede tardar unos segundos; es normal que la ventana parezca congelada
   mientras espera al motor.
3. En cuanto el bot diga `RUNNING`, abre Telegram, busca tu bot y envía `/start`.

### Los tres botones

| Botón | Qué hace |
|---|---|
| **Arrancar** | Arranca el motor si está parado y lanza el bot. Si ya hay una instancia, no duplica. |
| **Parar** | Para el bot. En modo v2 también para el motor. En modo v1 **no** toca el motor de WSL. |
| **Reiniciar** | Para todo y lo vuelve a arrancar. Útil después de actualizar. |

> El panel se puede cerrar sin miedo: el bot y el motor siguen corriendo. Para volver a ver su
> estado, abre el acceso directo de nuevo.

---

## 6. Primeros pasos en Telegram

1. Envía `/start`. Si es la primera vez, el bot te mostrará la lista de sesiones (o te creará
   una nueva al primer mensaje). Escribe `nueva` para crear una desde cero.
2. Escribe un mensaje normal, por ejemplo `Hola, ¿qué puedes hacer?`. Verás `Pensando...` y
   después la respuesta.
3. Elige el modelo del chat con `/model` (te lista los modelos y respondes con el número).
4. Comprueba el agente con `/agente`.

Si los modelos no responden (error de proveedor o cuota), abre la **app de escritorio de
OpenCode una vez** y autentica tus proveedores. El bot usa la misma cuenta.

---

## 7. Si tu OpenCode está en WSL

El instalador lo detecta solo: si no encuentra `opencode-cli.exe` en Windows pero sí `opencode`
dentro de una distro de WSL, te ofrece usar ese motor (**modo v1**). Responde **S**.

Solo hay una condición: dentro de WSL el motor debe escuchar en todas las interfaces, porque
Windows tiene que alcanzarlo.

```bash
# dentro de WSL
opencode serve --port 4096 --hostname 0.0.0.0
```

En segundo plano:

```bash
setsid nohup opencode serve --port 4096 --hostname 0.0.0.0 >/tmp/opencode-wsl.log 2>&1 &
```

WSL2 reenvía el `localhost` de Windows a la distro, así que el bot conecta a
`127.0.0.1:4096`. El `.env` queda así:

```ini
MODO=v1
OPENCODE_URL=http://127.0.0.1:4096
WSL_DISTRO=Ubuntu
WSL_CMD=opencode serve --port 4096 --hostname 0.0.0.0
```

El panel mostrará **"motor v1 (WSL): OK"** y, si está caído, lo arranca solo con `WSL_CMD`.
Pulsar **Parar** no apaga el motor de WSL, solo el bot.

> **Si no responde**: comprueba que WSL está arrancado; si `127.0.0.1:4096` no funciona desde
> Windows, usa la IP de WSL (`wsl hostname -I`) en `OPENCODE_URL`, o activa
> `networkingMode=mirrored` en `%USERPROFILE%\.wslconfig` y reinicia WSL.
>
> **Seguridad**: `--hostname 0.0.0.0` deja el motor accesible desde tu red local. Úsalo solo en
> redes de confianza.

---

## 8. Arranque automático (opcional)

Si quieres el panel a mano al iniciar sesión en Windows:

1. Pulsa `Win + R`, escribe `shell:startup` y pulsa Enter.
2. Copia ahí el acceso directo **Telegram Bot** del escritorio.

Seguirá haciendo falta pulsar **Arrancar** en el panel (es intencionado: así ves su estado).

---

## 9. Actualizar a una nueva versión

1. Para el bot desde el panel (**Parar**).
2. Descarga el ZIP de la nueva versión y descomprímelo **encima** de la misma carpeta.
   Conservará tu `.env` (no viene en el ZIP) y tu `.venv`.
3. Abre el panel y pulsa **Arrancar** o **Reiniciar**.

Si el instalador pide de nuevo el token, pulsa **S** a "¿Usar el token guardado?".

---

## 10. Desinstalar

Doble clic en **`desinstalar.cmd`**: para los procesos, borra el entorno `.venv` y el acceso
directo. Tus sesiones de OpenCode no se tocan (viven en la base de datos de la app).

Para borrarlo del todo, elimina también la carpeta (incluido el `.env`, que contiene el token).

---

## Qué crea el instalador

| Elemento | Dónde | Para qué |
|---|---|---|
| `.venv/` | carpeta del bot | Entorno de Python aislado |
| `.env` | carpeta del bot | Tu token y la configuración (no lo compartas) |
| `bot.log` | carpeta del bot | Log del bot (rota cada 5 MB, guarda 5) |
| `oc_shim.log` | carpeta del bot | Log del motor/shim |
| `sessions.json`, `models.json` | carpeta del bot | Qué sesión y modelo usa cada chat |
| `attachments/` | carpeta del bot | Fotos y documentos que envías por Telegram |
| **Telegram Bot** | Escritorio | Acceso directo al panel |
