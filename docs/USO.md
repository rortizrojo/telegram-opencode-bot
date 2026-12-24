# Guía de uso

Todo se hace desde Telegram. Esta guía explica los comandos, cómo funcionan las sesiones y los
trucos del día a día.

---

## Lo primero que tienes que saber

- **Un chat, una sesión.** Cada chat de Telegram donde esté el bot (tu privado, cada grupo)
  tiene su propia sesión de OpenCode: su historial, su modelo y su agente.
- **El modelo es por chat** (se cambia con `/model`). **El agente es por sesión** (se cambia
  con `/agente`).
- **Varias cosas a la vez**: puedes escribir en dos o tres chats distintos y el bot los atiende
  por separado, cada uno con su sesión.
- **Las sesiones son las de la app** (en modo v2): si eliges una sesión que ya tienes en el
  escritorio, continúas esa misma conversación desde Telegram.

---

## Comandos

| Comando | Para qué |
|---|---|
| `/start` | Primer contacto. Si ya tienes sesión, te lo dice; si no, te muestra la lista. |
| `/sesiones` | Lista las sesiones de OpenCode para elegir una u crear otra. |
| `/nueva` | Deja este chat sin sesión; el próximo mensaje crea una nueva. |
| `/archivar` | Oculta una sesión de la lista (no la borra). |
| `/desarchivar` | Vuelve a mostrar una sesión archivada. |
| `/model` (o `/models`) | Muestra el modelo actual y permite cambiarlo en este chat. |
| `/agente` (o `/agent`) | Muestra el agente de la sesión y permite cambiarlo. |
| `/parar` | Interrumpe el turno que esté en curso en este chat. |

---

## Hablar con el agente

Escribe un mensaje normal en el chat. El bot responde en el mismo chat:

1. Aparece `Pensando...`.
2. Mientras trabaja, verás las herramientas que usa en burbujas como
   `🛠️ Ejecutando: ...` con un botón **Ver detalle**.
3. Al terminar, borra `Pensando...` y te envía la respuesta final.

Si el agente necesita **permisos** (por ejemplo ejecutar un comando o editar un fichero), te
llegará un mensaje con botones:

- **Una vez** — permite solo esta vez.
- **Siempre** — lo permite siempre para esa sesión.
- **Denegar** — lo rechaza.

Si el agente tiene una **pregunta**, te llega un mensaje con las opciones como botones. Si
ninguna te vale, pulsa **✏️ Escribir** y responde con un mensaje normal.

Para **interrumpir** algo que tarda demasiado, envía `/parar`. También puedes simplemente enviar
otro mensaje: el bot aborta el turno anterior y empieza el nuevo.

---

## Sesiones: `/sesiones` y `/nueva`

`/sesiones` muestra la lista de sesiones, ordenadas por actividad reciente:

```
Sesiones disponibles:

1. Tareas trello Cosecha 2027  [build]
2. Modelos locales para programar con opencode  [build]  (pesada)
3. Puente Telegram↔opencode: claves API y modelos  [build]
4. telegram-163867049-20261214-2151  [build]

Responde con el numero de sesion, o escribe 'nueva' para crear una.
```

- Responde con el **número** para usar esa sesión en este chat.
- Escribe **`nueva`** para crear una sesión nueva.
- Escribe **`cancelar`** para quedar como estabas.

Detalles de la lista:

- `[build]` es el **agente** de esa sesión.
- `(pesada)` / `(media)` indica que la sesión acumula muchos tokens (puede ser más lenta y
  costosa).
- **`[solo escritorio]`** marca sesiones que existen en la base de datos de la app pero que el
  bot no puede abrir. Elige otra o crea una nueva.
- Si la lista no cabe en un mensaje, se envía en varios.

`/nueva` no borra nada: desvincula el chat de su sesión. El próximo mensaje crea una sesión
nueva que se llamará `telegram-<chat>-<fecha>`. Las sesiones antiguas siguen en `/sesiones` y
en la app.

---

## Cambiar el modelo: `/model`

`/model` te muestra el agente y el modelo actuales y la lista de modelos disponibles (de los
proveedores `opencode` y `opencode-go`). Respondes con el **número** del que quieras y el bot
te confirma:

```
Modelo cambiado a: opencode/big-pickle (Big Pickle)
```

- El modelo se guarda **por chat**: puedes tener uno distinto en cada grupo.
- Se aplica a los siguientes mensajes de ese chat.
- Pulsa el botón **❌ Cancelar** si no quieres cambiar nada.

---

## Cambiar el agente: `/agente`

`/agente` muestra el agente de la sesión y una botonera con los agentes disponibles:

```
Agente actual: build

Agentes disponibles:
- build
- plan
- general (subagente)
- explore (subagente)
- astra-architect (subagente)
- astra-reviewer (subagente)

Pulsa uno para cambiarlo en esta sesion.
```

Pulsa el agente que quieras y quedará guardado **en la sesión** (no solo en el chat). Eso
significa que si abres esa misma sesión en la app de escritorio, también tendrá ese agente.

- **`build`** es el agente normal: lee, edita y ejecuta.
- **`plan`** planifica antes de tocar nada (útil para pedirle un plan).
- Los marcados `(subagente)` son los que usan los propios agentes por dentro; puedes
  seleccionarlos igualmente si quieres.

---

## Varios chats a la vez (con un solo bot)

**No hace falta un bot por sesión.** Un solo bot atiende todos los chats que quieras.

| Quieres… | Cómo |
|---|---|
| Tu chat privado | Ya lo tienes: habla con el bot. |
| Tres chats separados | Crea **tres grupos** en Telegram y añade el bot a los tres. Cada grupo es un chat independiente. |
| Volver a tener otro privado con el mismo bot | No se puede: Telegram solo permite un privado por usuario y bot. Usa un grupo. |

Pasos recomendados para grupos:

1. Crea un grupo nuevo y añade tu bot (por su nombre de usuario) como miembro.
2. En **@BotFather** → `/mybots` → tu bot → *Bot Settings* → **Group Privacy** → *Turn off*.
   Sin esto, el bot en grupos solo recibe comandos, menciones y respuestas a sus mensajes.
3. Escribe en el grupo. Verás que cada grupo crea o usa su propia sesión:
   - `/sesiones` en cada grupo lista lo mismo, pero cada uno puede elegir una diferente.
   - `/model` y `/agente` se cambian por separado.
   - Puedes tener a la vez un turno largo en un grupo y otro corto en otro: no se bloquean.

> Si dos chats eligen **la misma sesión**, ambos escriben en la misma conversación. El bot avisa
> `(Sesión compartida con N chat(s) más)` y solo entrega las respuestas al chat que lanzó el
> turno.

---

## Fotos y documentos

Puedes enviar al bot una **foto** o un **documento** (por ejemplo un `.zip`, `.pdf`, un log o
un `.cs`). El bot:

1. Lo descarga en `attachments/` dentro de su carpeta.
2. Le dice al agente la ruta y, si online, tu pie de foto como instrucción.

Ejemplo: envías una captura con el pie `"¿Qué ves en esta captura?"` y el agente puede leerla.

---

## Capturas de pantalla del agente

Si una herramienta de OpenCode (por ejemplo `rust-qa` → `capture_screen`) devuelve una imagen,
el bot la envía como **foto** con el pie:

```
📸 Captura
```

La burbuja de la herramienta indica **(con captura)** para que sepas a cuál corresponde.

---

## Burbuja "Ver detalle"

Las herramientas que usa el agente (shell, escribir/leer ficheros, búsquedas…) se muestran en
una burbuja pequeña con un botón:

- **Ver detalle** → despliega la entrada y la salida.
- **Ocultar detalle** → la vuelve a cerrar.

Así el chat queda limpio y solo ves lo importante, sin perder el detalle técnico.

---

## Trucos

- **Contexto limpio**: si una conversación se ha vuelto liosa, `/nueva` y empiezas fresca; los
  modelos suelen responder mejor.
- **Planificar antes de tocar**: cambia a `/agente plan`, pide un plan y, cuando te guste,
  vuelve a `/agente build` para ejecutarlo.
- **Trabajos largos**: si un turno se queda colgado, `/parar` y lo relanzas. El bot también
  corta solo a los 10 minutos sin actividad.
- **Respuestas largas**: si la respuesta supera el límite de Telegram, el bot la divide en varios
  mensajes.
- **Modelos que fallan**: si un modelo da error de cuota o proveedor, cámbiate con `/model` a
  otro (por ejemplo `opencode-go/...` o `opencode/big-pickle`).
- **¿Qué modelo uso ahora?**: pregunta `¿qué modelo usas?` en el chat y el bot te lo dice.
