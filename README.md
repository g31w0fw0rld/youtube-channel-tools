# YouTube Channel Tools

Userscript that organizes YouTube channels into favorite and avoid lists, and acts on them as you browse. / Userscript que organiza los canales de YouTube en listas de favoritos y a evitar, y actúa sobre ellas mientras navegas.

> [!WARNING]
> **AUTO-ACTIONS ARE OFF BY DEFAULT AND CARRY REAL RISK / LAS AUTO-ACCIONES ESTÁN APAGADAS POR DEFECTO Y TIENEN RIESGO REAL:** YouTube forbids automated interactions in its Terms of Service. The guardrails lower the risk but do not remove it — the worst reported outcome is shadow-throttling, the worst theoretical one is account suspension. / YouTube prohíbe las interacciones automatizadas en sus condiciones de servicio. Los guardarraíles bajan el riesgo pero no lo eliminan: el peor caso reportado es el shadow-throttle, el peor teórico la suspensión de la cuenta.

**⚡ Quick install / Instalación rápida:** **[Install / Instalar](https://github.com/g31w0fw0rld/youtube-channel-tools/raw/main/youtube-channel-tools.user.js)** — also on / también en [GreasyFork](https://greasyfork.org/scripts/576532) · [OpenUserJS](https://openuserjs.org/scripts/g31w0fw0rldgmail.com/YouTube_Channel_Tools).

> You need a userscript manager first: [Violentmonkey](https://violentmonkey.github.io/) (open source) or [Tampermonkey](https://www.tampermonkey.net/). On Chrome and Edge, also turn on **Allow user scripts** on the extension's own page in `chrome://extensions` — without it nothing runs. Step-by-step under [English](#english).
>
> Necesitas antes un gestor de userscripts: [Violentmonkey](https://violentmonkey.github.io/) (código abierto) o [Tampermonkey](https://www.tampermonkey.net/). En Chrome y Edge, activa además **Allow user scripts** en la página de la propia extensión en `chrome://extensions`; sin eso no se ejecuta nada. Pasos detallados en [Español](#español).

![The Favorite and Avoid buttons next to the subscribe button on a video page, with the dislike count restored](docs/screenshot-video.png)

*Video page: **Favorite** and **Avoid** sit next to Subscribe, and the dislike count is back beside the likes. / Página de vídeo: **Favorite** y **Avoid** van junto a Suscribirse, y el conteo de dislikes vuelve junto a los likes.*

<img src="docs/screenshot-favorites.png" width="480" alt="The manager's Favorites tab listing a channel with its Remove button">

<img src="docs/screenshot-avoid.png" width="480" alt="The manager's Avoid tab listing a channel with its Remove button">

*The two lists, each channel removable in one click, with Export / Import at the bottom. / Las dos listas, cada canal se quita con un clic, con Exportar / Importar al pie.*

<img src="docs/screenshot-settings.png" width="480" alt="The Settings tab showing the visual options, the dislike-count privacy mode and the start of the auto-actions section">

<img src="docs/screenshot-settings-auto.png" width="480" alt="The rest of the Settings tab: the auto-action limits, the active guardrails and the current-status diagnostic">

*Settings: the visual options, the three privacy modes for the dislike count, and the auto-action section behind its warning — its four limits, the list of active guardrails and the current-status diagnostic. / Ajustes: las opciones visuales, los tres modos de privacidad del conteo de dislikes, y la sección de auto-acciones tras su aviso — sus cuatro límites, la lista de guardarraíles activos y el diagnóstico de estado actual.*

## English

### What it does

**The two lists**
- Mark any channel as **Favorite** or **Avoid**, from the channel's own page or straight from a video. The lists live in your browser.
- The buttons appear the same way on **regular videos, on Shorts** — which get their own action bar — **and on mobile** (`m.youtube.com`).
- **Hide "avoid":** takes videos from avoided channels out of your feed entirely. **Regular video cards only.** YouTube's Shorts thumbnails (`ytm-shorts-lockup-view-model-v2`) carry no reference to the channel at all — not in the DOM, not in their view-model props, only the `/shorts/<id>` link — so there is nothing to match them by. Recognising them would mean one request per thumbnail, which this script will not do.
- **Video notice:** a banner on the video page when what you are watching comes from a marked channel, either kind.
- **Export / Import:** your lists and settings as a JSON file, so you can back them up or move them to another browser.

**Dislike count**
- Puts the dislike count back next to the likes on a video page, from the public **Return YouTube Dislike** API. YouTube stopped publishing that number in 2021, so there is no way to work it out locally — it has to be asked for.
- **Not on Shorts.** YouTube retired the dislike button there in June 2026 (staggered by region), so there is no button to put a count on — and nothing to count either: RYD builds its numbers from clicks on that button, so a Short's figure would be an extrapolation from next to no votes. Where the button is still around, the count still shows up. Where it is gone, the script does not even send the request.
- **Three privacy modes**, because that lookup is the only thing the script ever sends anywhere: *automatic* (looks it up when you open a video), *only on demand* (nothing goes out until you click the 👎 ? button), and *disabled* (the script stays fully local). See the privacy section below for exactly what the request contains.

**Auto-actions — optional, off by default**
- Can press like or dislike for you on videos from your lists. Read the warning above before turning it on.
- On Shorts it can still like, but it cannot dislike: the button is gone. After three tries on the same Short it stops trying and says so in the diagnostic.
- **Simulated mode** logs and notifies what it *would* have done without clicking anything. Use it first.
- **Six guardrails run whether you like it or not:** it requires an active session, skips if the button is already pressed, skips if you cast the opposite vote yourself, skips if the button is disabled, acts once per video per session, and counts only real playback time — not paused, not seeked.
- **Four limits you set yourself:** actions per hour, minimum playback time before acting, and the minimum and maximum of the random delay.
- **Current status:** a diagnostic inside Settings that tells you in plain words why it acted, or which of the conditions above stopped it. That is what turns "nothing happened" into an answer.

**Manager**
- Four tabs — Favorites, Avoid, Settings, Learn more — opened from a **floating button** available on any YouTube page, which you can hide from Settings if you would rather not see it.

**Language:** automatic Spanish / English detection, following the language YouTube serves the page in.

**Install:**
1. Install a userscript manager: [Violentmonkey](https://violentmonkey.github.io/) (open source, Chrome/Edge/Firefox) or [Tampermonkey](https://www.tampermonkey.net/). On Chrome and Edge, also turn on **Allow user scripts** on the extension's own page in `chrome://extensions` — without it nothing runs.
2. Open the installer: [youtube-channel-tools.user.js](https://github.com/g31w0fw0rld/youtube-channel-tools/raw/main/youtube-channel-tools.user.js) (also on [GreasyFork](https://greasyfork.org/scripts/576532) and [OpenUserJS](https://openuserjs.org/scripts/g31w0fw0rldgmail.com/YouTube_Channel_Tools)).

**Sites:** `youtube.com`, `m.youtube.com`

## Español

### Qué hace

**Las dos listas**
- Marca cualquier canal como **Favorito** o **Evitar**, desde la página del propio canal o directamente desde un vídeo. Las listas viven en tu navegador.
- Los botones aparecen igual en **vídeos normales, en Shorts** —que reciben su propia barra de acciones— **y en móvil** (`m.youtube.com`).
- **Ocultar «evitar»:** saca de tu feed por completo los vídeos de los canales que evitas. **Solo las tarjetas de vídeo normales.** Las miniaturas de Shorts (`ytm-shorts-lockup-view-model-v2`) no traen ninguna referencia al canal —ni en el DOM ni en las propiedades de su view-model, solo el enlace `/shorts/<id>`—, así que no hay con qué reconocerlas. Hacerlo exigiría una petición por miniatura, y eso este script no lo hace.
- **Aviso en el vídeo:** un banner en la página cuando lo que estás viendo es de un canal marcado, de cualquiera de los dos tipos.
- **Exportar / Importar:** tus listas y ajustes en un archivo JSON, para respaldarlos o llevarlos a otro navegador.

**Conteo de dislikes**
- Devuelve el conteo de dislikes junto a los likes en la página de un vídeo, desde la API pública de **Return YouTube Dislike**. YouTube dejó de publicar ese número en 2021, así que no hay forma de calcularlo localmente: hay que preguntarlo.
- **En Shorts no.** YouTube retiró ahí el botón de dislike en junio de 2026 (escalonado por región), así que no hay botón donde poner el conteo —ni nada que contar: RYD arma sus números con los clics en ese botón, o sea que la cifra de un Short sería una extrapolación sobre casi ningún voto—. Donde el botón siga estando, el conteo sigue apareciendo. Donde ya no esté, el script ni manda la petición.
- **Tres modos de privacidad**, porque esa consulta es lo único que el script envía a ningún sitio: *automático* (lo consulta al abrir el vídeo), *solo si lo pido* (no sale nada hasta que pulses el botón 👎 ?) y *desactivado* (el script queda del todo local). Abajo, en privacidad, está exactamente qué lleva la petición.

**Auto-acciones — opcionales, apagadas por defecto**
- Pueden pulsar like o dislike por ti en los vídeos de tus listas. Lee el aviso de arriba antes de activarlas.
- En Shorts todavía pueden dar like, pero no dislike: el botón ya no existe. Tras tres intentos en el mismo Short dejan de intentarlo y lo dicen en el diagnóstico.
- El **modo simulado** registra y avisa de lo que *habría* hecho, sin pulsar nada. Úsalo primero.
- **Seis guardarraíles corren quieras o no:** requiere sesión iniciada, omite si el botón ya está pulsado, omite si el voto opuesto lo pusiste tú, omite si el botón está deshabilitado, actúa una sola vez por vídeo y sesión, y solo cuenta tiempo de reproducción real — ni pausado ni adelantado.
- **Cuatro límites que pones tú:** acciones por hora, tiempo mínimo de reproducción antes de actuar, y el mínimo y el máximo del retardo aleatorio.
- **Estado actual:** un diagnóstico dentro de Ajustes que te dice en palabras llanas por qué actuó, o cuál de las condiciones de arriba lo detuvo. Eso es lo que convierte un "no pasó nada" en una respuesta.

**Gestor**
- Cuatro pestañas —Favoritos, Evitar, Ajustes, Saber más— que se abren desde un **botón flotante** disponible en cualquier página de YouTube, y que puedes ocultar desde Ajustes si prefieres no verlo.

**Idioma:** detección automática español / inglés, siguiendo el idioma con el que YouTube sirve la página.

**Instalación:**
1. Instala un gestor de userscripts: [Violentmonkey](https://violentmonkey.github.io/) (código abierto, Chrome/Edge/Firefox) o [Tampermonkey](https://www.tampermonkey.net/). En Chrome y Edge, activa además **Allow user scripts** en la página de la propia extensión en `chrome://extensions`; sin eso no se ejecuta nada.
2. Abre el instalador: [youtube-channel-tools.user.js](https://github.com/g31w0fw0rld/youtube-channel-tools/raw/main/youtube-channel-tools.user.js) (también en [GreasyFork](https://greasyfork.org/scripts/576532) y [OpenUserJS](https://openuserjs.org/scripts/g31w0fw0rldgmail.com/YouTube_Channel_Tools)).

**Sitios:** `youtube.com`, `m.youtube.com`

## Privacy / Privacidad

**EN:** your channel lists and settings stay in your browser only, in the userscript manager's storage (key `yct-state`); export/import is a local JSON file. The only thing that leaves your browser is the **ID of the video you are watching**, sent to the public Return YouTube Dislike API (`returnyoutubedislikeapi.com`, the only host declared in `@connect`) to ask for its count: YouTube has not published that number since 2021, so there is no way to compute it locally. That request goes **without cookies** (`anonymous`), is read-only —it never sends your votes— and RYD sees the ID and your IP, never your lists, your settings or your identity. Under **Settings → Privacy** you can switch it to "only on demand" (no request goes out until you click) or turn it off, leaving the script 100% local. Auto-actions are off by default and, if you enable them, they press YouTube's own buttons with your session. Nothing is sent to the script author.

**ES:** tus listas de canales y tus ajustes se guardan solo en tu navegador, en el almacenamiento del gestor de userscripts (clave `yct-state`); el exportar/importar es un JSON local. Lo único que sale de tu navegador es el **ID del video que estás viendo**, enviado a la API pública de Return YouTube Dislike (`returnyoutubedislikeapi.com`, el único host declarado en `@connect`) para pedir su conteo: YouTube no publica ese dato desde 2021, así que no hay forma de calcularlo localmente. Esa petición va **sin cookies** (`anonymous`), es de solo lectura —nunca envía tus votos— y RYD ve el ID y tu IP, nunca tus listas, tus ajustes ni tu identidad. En **Ajustes → Privacidad** puedes pasarlo a "solo si lo pido" (no sale ninguna petición hasta que hagas clic) o desactivarlo, y entonces el script queda 100% local. Las auto-acciones están apagadas por defecto y, si las activas, pulsan los propios botones de YouTube con tu sesión. No se envía nada al autor del script.

## Support / Apoyar

This is part of something I'm building to grow. If it helps you and you'd like to support it, you can tip me on **[Ko-fi](https://ko-fi.com/g31w0fw0rld)** —only if you want—; and if a cause needs it more than I do, help that one instead.

Esto es parte de algo que estoy construyendo para crecer. Si te sirve y quieres apoyar, puedes invitarme un café en **[Ko-fi](https://ko-fi.com/g31w0fw0rld)** —solo si quieres—; y si hay una causa que lo necesite más que yo, ayúdala a ella.

---
Author / Autor: **g31w0fw0rld** · License / Licencia: **MIT**
