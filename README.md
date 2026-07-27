# YouTube Channel Tools

Userscript de Tampermonkey para organizar canales (favoritos / a evitar), ver el conteo de dislikes y acciones opcionales. / Tampermonkey userscript to organize channels (favorites / avoid), see the dislike count and optional actions.

## Español

**Qué hace:**
- **Favoritos / Evitar:** marca canales desde su página o desde los videos; se guardan localmente. Se resaltan en feed, búsqueda, sidebar, watch y Shorts.
- **Ocultar "evitar":** quita de tu feed los videos de los canales que evitas.
- **Aviso en el video:** banner cuando el video es de un canal marcado.
- **Conteo de dislikes:** mediante la API pública de **Return YouTube Dislike** (solo lectura; sin envío de votos).
- **Auto-like / auto-dislike opcional** (también en Shorts) con guardarraíles y modo simulado.
- **Exportar / Importar** tus listas y ajustes en JSON, y **botón flotante** para abrir el gestor.

> ⚠️ Las **auto-acciones** están desactivadas por defecto: YouTube prohíbe las interacciones automatizadas. Actívalas bajo tu propio riesgo.

**Instalación:**
1. Instala [Tampermonkey](https://www.tampermonkey.net/).
2. Abre el instalador: [youtube-channel-tools.user.js](https://github.com/g31w0fw0rld/youtube-channel-tools/raw/main/youtube-channel-tools.user.js) (también en [GreasyFork](https://greasyfork.org/es-419/users/1590477-g31w) y [OpenUserJS](https://openuserjs.org/users/g31w0fw0rldgmail.com/scripts)).

**Sitios:** `youtube.com`, `m.youtube.com`

## English

**What it does:**
- **Favorites / Avoid:** mark channels from their page or from videos; stored locally. Highlighted in feed, search, sidebar, watch and Shorts.
- **Hide "avoid":** removes videos from avoided channels out of your feed.
- **On-video notice:** a banner when the video is from a marked channel.
- **Dislike count:** via the public **Return YouTube Dislike** API (read-only; no votes sent).
- **Optional auto-like / auto-dislike** (also on Shorts) with guardrails and a dry-run mode.
- **Export / Import** your lists and settings as JSON, plus a **floating button** to open the manager.

> ⚠️ **Auto-actions** are off by default: YouTube forbids automated interactions. Enable them at your own risk.

**Install:**
1. Install [Tampermonkey](https://www.tampermonkey.net/).
2. Open the installer: [youtube-channel-tools.user.js](https://github.com/g31w0fw0rld/youtube-channel-tools/raw/main/youtube-channel-tools.user.js) (also on [GreasyFork](https://greasyfork.org/es-419/users/1590477-g31w) and [OpenUserJS](https://openuserjs.org/users/g31w0fw0rldgmail.com/scripts)).

**Sites:** `youtube.com`, `m.youtube.com`

## Privacidad / Privacy

**ES:** tus listas de canales y tus ajustes se guardan solo en tu navegador, en el almacenamiento del gestor de userscripts (clave `yct-state`); el exportar/importar es un JSON local. Lo único que sale de tu navegador es el **ID del video que estás viendo**, enviado a la API pública de Return YouTube Dislike (`returnyoutubedislikeapi.com`, el único host declarado en `@connect`) para pedir su conteo: YouTube no publica ese dato desde 2021, así que no hay forma de calcularlo localmente. Esa petición va **sin cookies** (`anonymous`), es de solo lectura —nunca envía tus votos— y RYD ve el ID y tu IP, nunca tus listas, tus ajustes ni tu identidad. En **Ajustes → Privacidad** puedes pasarlo a "solo si lo pido" (no sale ninguna petición hasta que hagas clic) o desactivarlo, y entonces el script queda 100% local. Las auto-acciones están apagadas por defecto y, si las activas, pulsan los propios botones de YouTube con tu sesión. No se envía nada al autor del script.

**EN:** your channel lists and settings stay in your browser only, in the userscript manager's storage (key `yct-state`); export/import is a local JSON file. The only thing that leaves your browser is the **ID of the video you are watching**, sent to the public Return YouTube Dislike API (`returnyoutubedislikeapi.com`, the only host declared in `@connect`) to ask for its count: YouTube has not published that number since 2021, so there is no way to compute it locally. That request goes **without cookies** (`anonymous`), is read-only —it never sends your votes— and RYD sees the ID and your IP, never your lists, your settings or your identity. Under **Settings → Privacy** you can switch it to "only on demand" (no request goes out until you click) or turn it off, leaving the script 100% local. Auto-actions are off by default and, if you enable them, they press YouTube's own buttons with your session. Nothing is sent to the script author.

## Apoyar / Support

Esto es parte de algo que estoy construyendo para crecer. Si te sirve y quieres apoyar, puedes invitarme un café en **[Ko-fi](https://ko-fi.com/g31w0fw0rld)** —solo si quieres—; y si hay una causa que lo necesite más que yo, ayúdala a ella.

This is part of something I'm building to grow. If it helps you and you'd like to support it, you can tip me on **[Ko-fi](https://ko-fi.com/g31w0fw0rld)** —only if you want—; and if a cause needs it more than I do, help that one instead.

---
Autor / Author: **g31w0fw0rld** · Licencia / License: **MIT**
