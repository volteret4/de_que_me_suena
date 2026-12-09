# ¿De qué me suena?

Juego web: suena un trozo de una canción y hay que acertar cuál es entre varias opciones (4 por defecto). Se puede instalar como app. Cuanto antes aciertes, más puntos.

- **Canciones** (no hace falta cuenta salvo en la primera). Por defecto salen de **ListenBrainz**, sin clave:
  - *Mis escuchas*: `stats/user/…/recordings` (última semana, mes, trimestre, semestre o año completos, o todas) o las escuchas entre dos fechas (`user/…/listens`, hasta 15 000).
  - *Estilos*: artistas que MusicBrainz clasifica con esa etiqueta, los 12 más escuchados en ListenBrainz, y lo más popular de cada uno (`lb-radio/artist`). Las décadas usan `lb-radio/tags` y se filtran por la fecha de publicación. Varios estilos van a partes iguales.
  - *Un país*: ListenBrainz no lo da; son las listas oficiales «Deezer Charts» de cada país.
  - *Artistas*: lo más escuchado de uno o varios artistas, mezclado. Antes de jugar, cada entrada se busca en MusicBrainz (con oyentes de ListenBrainz) y se queda en un solo artista exacto. Si hay duda (otro artista que contiene el nombre es más escuchado, como «sabina» → Joaquín Sabina, o uno diez veces más escuchado sugiere una errata), se ofrecen las opciones con sus oyentes y un botón para saltar esa entrada.
  - *Éxitos*: lo más escuchado del último mes en ListenBrainz, con tres canciones por artista como mucho.
  - *Lista de Deezer*: cualquier lista pública por su enlace; trae los fragmentos incluidos.
- **Last.fm** (opcional): en *Ajustes → Datos de escuchas* se puede cambiar a Last.fm con una API key propia (de pago); se guarda solo en el navegador. Récords y ranking no se mezclan con los de ListenBrainz.
- **Límites**: ListenBrainz admite 30 peticiones cada 10 s y MusicBrainz una por segundo; la página espera sola cuando hace falta. `popularity/top-recordings-for-artist` y `explore/lb-radio` piden token si la respuesta no está en caché, por eso no se usan.
- **Audio**: fragmentos de 30 s de Deezer (JSONP) y, si no hay, de iTunes.
- **Fondo**: bandas de frecuencia (por defecto) u osciloscopio con lo que suena (Web Audio `AnalyserNode` + canvas; Deezer e iTunes sirven los fragmentos con CORS).
- **Guardado**: ajustes, récords (uno por fuente) y canciones sin fragmento en `localStorage`.
- **Enlaces**: la dirección guarda la fuente para compartirla: `?user=…&period=…`, `?tag=80s,synthpop`, `?country=spain`, `?artist=Radiohead,Queen`, `?chart=1`, `?playlist=<id>` (con `&fm=1` si se jugó con Last.fm).

Es una página estática para GitHub Pages, sin servidor ni ficheros que subir.

## Retos

Al acabar, «Retar a alguien» copia un enlace `?reto=…` con la partida entera comprimida: canciones, opciones, punto de inicio de cada trozo, ajustes y tu resultado en cada ronda. Quien lo abre juega exactamente lo mismo y al final ve la comparación. No necesita base de datos.

## Ranking (opcional, con Firebase)

Si `FIREBASE_CONFIG` en `index.html` es `null`, el ranking no aparece y no se carga nada de Firebase. Para activarlo:

1. Crea un proyecto en <https://console.firebase.google.com> (el plan gratuito Spark basta).
2. *Authentication* → *Sign-in method*: activa **Google**. En *Settings → Authorized domains* añade `volteret4.github.io`.
3. *Firestore Database*: créala en modo producción y pega en *Rules* el contenido de [`firestore.rules`](firestore.rules).
4. *Configuración del proyecto* → *Tus apps* → añade una app web y copia el objeto `firebaseConfig` en `FIREBASE_CONFIG`.

Funcionamiento:

- Cada persona entra con Google y elige si sus partidas son **privadas** (por defecto: no se publica nada) o **públicas**. Al pasar a privadas se borran sus puntuaciones publicadas.
- Se guarda solo la mejor puntuación de cada persona en cada tabla. Una tabla es una fuente más los ajustes que cambian la puntuación; cada reto tiene su propia tabla.
- «Mis escuchas» no tiene ranking (cada cual juega con sus canciones), pero un reto hecho con ellas sí.
- Las reglas solo dejan escribir lo propio y rechazan puntuaciones imposibles (más de 2000 por acierto). Como la puntuación se calcula en el navegador, alguien con maña podría inflarla dentro de ese límite.

## Ajustes

- **Partida**: por rondas o contrarreloj, número de rondas o tiempo total, tiempo por canción, y si tras responder espera a «Siguiente» o sigue sola a los N segundos. En contrarreloj, segundos que suma acertar y que resta fallar o agotar el tiempo (como en la app Android).
- **Dificultad**: canciones en juego, número de opciones (2–9; con más de 4 se ven en dos columnas compactas y se responde con las teclas 1–9), opciones falsas al azar o del mismo artista, carátulas en las opciones, qué se ve en cada opción (solo título, título y artista o también el álbum, como los campos visibles de la app), inicio del trozo.
- **Puntos**: penalización por fallo, bonus por racha (+10 % por cada acierto seguido, hasta ×2, como en la app) y premio según popularidad. Popularidad y racha juntas no pasan de ×2, que es lo que admiten las reglas del ranking.
- **Fondo**: bandas de frecuencia u osciloscopio.
- **App**: botón para instalarla (solo aparece si se puede y aún no está instalada).

Los ajustes nuevos solo entran en la clave del récord y del ranking si no tienen el valor de siempre (4 opciones, sin racha, reloj sin sumas ni restas, título y artista): así las tablas y los retos de antes siguen valiendo.

## App (PWA)

Se puede instalar como app (`manifest.webmanifest`, `sw.js`, iconos en `icons/`, los mismos que la app Android). La primera visita muestra una vez un aviso para instalarla: en Chrome/Edge con el botón del navegador, y en iOS o en otros navegadores de Android con los pasos a mano. Quien lo descarte la tiene luego en *Ajustes → App*. El service worker guarda solo la página y los iconos (la página va primero a la red, para que lleguen los cambios); canciones, fragmentos y carátulas siempre van por la red. Al cambiar `sw.js` sube `CACHE`.

## Probar en local

```bash
python3 -m http.server 8000
```
