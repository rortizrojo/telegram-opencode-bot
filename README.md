# Bot de Telegram para OpenCode

[![Licencia: MIT](https://img.shields.io/badge/licencia-MIT-green.svg)](LICENSE)
[![Última versión](https://img.shields.io/badge/descarga-v1.3.0-blue.svg)](https://github.com/rortizrojo/telegram-opencode-bot/releases/latest)
![Windows](https://img.shields.io/badge/Windows-10%2F11-0078D6)

Controla [OpenCode](https://opencode.ai) desde Telegram: le escribes por el móvil y el agente
trabaja en tu PC (lee, edita y ejecuta código), devolviéndote la respuesta al chat.

Con la app de escritorio comparte **las mismas sesiones**: lo que hablas por Telegram lo puedes
continuar en la app y al revés. Si tu OpenCode está dentro de **WSL**, el bot también funciona
en modo v1 (habla directo con ese motor).

---

## ⚡ Instalación en 3 pasos

1. Crea un bot en **@BotFather** (`/newbot`) y copia el token.
2. Descarga el ZIP desde [Releases](https://github.com/rortizrojo/telegram-opencode-bot/releases/latest),
   descomprímelo en una carpeta fija y **doble clic en `instalar.cmd`**.
3. Abre el acceso directo **Telegram Bot** del escritorio, pulsa **Arrancar** y en Telegram
   envía `/start` a tu bot.

> ¿Es la primera vez? La guía paso a paso, con capturas de cada pantalla y qué hacer si algo
> falla, está en **[docs/INSTALACION.md](docs/INSTALACION.md)**.

---

## ✨ Qué puedes hacer

| | |
|---|---|
| 💬 **Hablar con el agente** | Texto, fotos y documentos. Te responde en el mismo chat. |
| 🔗 **Mismas sesiones que la app** | Modo v2: las sesiones y el contexto son los de OpenCode. |
| 🗂️ **Varias sesiones a la vez** | Cada chat (grupo) es una sesión independiente con su modelo y agente. |
| 🧠 **Modelo por chat** | `/model` cambia el modelo solo en ese chat. |
| 🤖 **Agente por sesión** | `/agente` muestra y cambia el agente (`build`, `plan`…). |
| ❓ **Preguntas con botones** | Las preguntas del agente llegan como botones; respondes con un toque. |
| 🛡️ **Permisos desde Telegram** | Aprobar o denegar ejecución de comandos y ediciones. |
| 🔧 **Detalle colapsable** | Las herramientas se agrupan en "Ver detalle" para no llenar el chat. |
| 📸 **Capturas de pantalla** | Las imágenes que devuelve OpenCode se envían como foto. |
| 🛑 **Parar a mano** | `/parar` aborta el turno en curso. |
| 🔌 **Funciona con la app cerrada** | El panel arranca su propio motor (modo v2). |
| 🐧 **También con WSL** | Detecta OpenCode dentro de WSL y usa modo v1 automáticamente. |

---

## 📚 Documentación

| Guía | Qué encontrarás |
|---|---|
| [Instalación](docs/INSTALACION.md) | Paso a paso: BotFather, instalador, panel, primer `/start`, WSL y actualizar |
| [Uso](docs/USO.md) | Comandos, sesiones, modelos, agentes, grupos, adjuntos y trucos |
| [Configuración](docs/CONFIGURACION.md) | Todas las variables de `.env`, ficheros del bot, puertos |
| [Solución de problemas](docs/PROBLEMAS.md) | Errores típicos, cómo leer los logs y qué revisar |
| [Arquitectura](docs/ARQUITECTURA.md) | Cómo funciona por dentro, API del shim y cómo contribuir |

---

## 📌 Requisitos

| Cosa | Detalle |
|---|---|
| Windows 10/11 | Es donde corre el panel y el bot |
| Python 3.10+ | El instalador te lo ofrece si falta |
| OpenCode | La app de escritorio (motor v2) **o** OpenCode dentro de WSL (v1) |
| Un bot de Telegram | Gratis con **@BotFather** |
| Cuenta de OpenCode | Autenticada en la app, para que los modelos respondan |

No necesitas saber programar ni tocar la consola: todo se hace con doble clic y el panel.

---

## 💬 Comandos de Telegram

| Comando | Para qué |
|---|---|
| `/start` | Primer contacto y estado de la sesión del chat |
| `/sesiones` | Lista las sesiones (las mismas que ves en la app) para elegir otra |
| `/nueva` | Deja el chat sin sesión para que el próximo mensaje cree una nueva |
| `/archivar` · `/desarchivar` | Oculta o recupera sesiones de la lista |
| `/model` | Cambia el modelo del chat (responde con el número) |
| `/agente` | Muestra y cambia el agente de la sesión (`build`, `plan`…) |
| `/parar` | Interrumpe el turno que esté en curso |

También puedes **enviar fotos y documentos**: el bot los guarda en `attachments/` y le pasa la
ruta al agente para que trabajen con ellos.

---

## 🔒 Seguridad (lee esto)

- **`.env` contiene el token de tu bot.** No lo compartas ni lo subas a ningún repositorio
  (el `.gitignore` ya lo excluye).
- El agente puede **ejecutar comandos y editar ficheros** en el PC donde corre. Ajusta los
  permisos en `%USERPROFILE%\.config\opencode\opencode.json` si quieres restringirlo.
- En grupos, cualquiera que pueda escribir en el grupo puede hablar con el bot: añádelo solo a
  grupos de confianza y activa *Group Privacy* si solo lo quieres para menciones.
- En **modo v1** el motor de WSL debe escuchar en `0.0.0.0`; eso lo deja visible en tu red local.
  Hazlo solo en redes de confianza.

---

## 🤝 Contribuir

Las ideas, informes de errores y *pull requests* son bienvenidos. Mira
[docs/ARQUITECTURA.md](docs/ARQUITECTURA.md) para entender las piezas y
[abre un issue](https://github.com/rortizrojo/telegram-opencode-bot/issues) si encuentras algo.

1. Haz un fork y crea una rama: `git checkout -b mi-mejora`
2. Prueba tu cambio con el instalador en una carpeta limpia.
3. Abre un *pull request* explicando qué resuelve.

---

## 📄 Licencia

**MIT** — puedes usarlo, modificarlo, venderlo y redistribuirlo conservando el aviso de
copyright. Ver [LICENSE](LICENSE).

Hecho por **Chicano**.
