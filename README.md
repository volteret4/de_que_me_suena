# ¿De qué me suena?

Juego web: suena un trozo de una canción y hay que acertar cuál es entre varias opciones (4 por defecto). Cuanto antes aciertes, más puntos. Se puede instalar como app.

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/de_que_me_suena/)

Sigue el aspecto y las funciones de la app Android del mismo nombre, pero solo con música **online**: la del móvil y la de Navidrome/Airsonic se juegan con la app (o instalando la app en local). Las semillas sirven en las dos y la web juega los retos de la app.

## Instalación

No hace falta: se juega en la [versión pública](https://volteret4.github.io/de_que_me_suena/), que además se puede [instalar como app](#app-pwa). La app de Android está en [apps](https://volteret4.github.io/apps/). Para tener tu propia copia de la web:

```bash
git clone https://github.com/volteret4/de_que_me_suena.git && cd de_que_me_suena
```

```bash
python3 -m http.server 8000
```

Se abre en <http://localhost:8000>.

## Uso

Abre <https://volteret4.github.io/de_que_me_suena/>, escribe tu nombre, elige un modo de juego y pulsa **Jugar**. Al terminar puedes mandar un reto a otra persona con un enlace. En una copia local se juega igual.

## Pantallas

Como en la app, la portada es el icono y una barra con tres botones:

- **Jugar**: los *Modos de juego* van plegados (se ve el elegido y se despliegan al tocarlo), con sus opciones debajo; abajo, *★ Favoritas y semillas* y *Jugar*.
- **Multijugador**: pegar un reto de la app o una semilla, el ranking y cómo retar con un enlace. La partida para varios en la misma sala (anfitrión, votos, equipos, tele) es de la app: el anfitrión necesita el móvil.
- **Ajustes**: tu nombre, Partida, Dificultad, Apariencia, Avanzadas y Puntuaciones.

El nombre se pide una vez al entrar y se cambia en Ajustes. El «atrás» del navegador (o del móvil) vuelve a la pantalla anterior.

## Modos de juego

- **Mis escuchas**: aparece si pones tu usuario de ListenBrainz en *Ajustes → Avanzadas* (o abres un enlace `?user=…`). `stats/user/…/recordings` en un periodo, o las escuchas entre dos fechas (`user/…/listens`, hasta 15 000). Con Last.fm (opcional, API key propia de pago) en *Avanzadas → Last.fm*.
- **Género**: hasta tres listas de los editores de Deezer por género; si no hay, la etiqueta de MusicBrainz vía `lb-radio/tags`. Los que escribas se quedan propuestos (la ✕ los quita). Varios se mezclan a partes iguales.
- **Década**: las listas de éxitos de Deezer de cada década (50s a 2020s), en rejilla; varias se mezclan.
- **País**: las listas oficiales «Deezer Charts» de cada país.
- **Artistas**: lo más escuchado de cada uno en Deezer, mezclado, con sugerencias al escribir. Si un nombre encaja con varios artistas se pregunta cuál (con sus fans). «＋ Guardar como lote» guarda los artistas escritos con un nombre; un toque los vuelve a poner y la ✕ borra el lote.
- **Éxitos**: lo más escuchado ahora en Deezer.
- **Listas**: una lista o un álbum público de Deezer. Las de YouTube, Spotify y Tidal (y los enlaces cortos `deezer.page.link`) no se pueden leer desde el navegador por CORS: solo en la app.

Audio: fragmentos de 30 s de Deezer (JSONP, su API no manda CORS) y, si no hay, de iTunes. ListenBrainz admite 30 peticiones cada 10 s; la página espera sola cuando hace falta.

## Ajustes

Los mismos que la app para la fuente online, con sus valores por defecto:

- **Partida**: por rondas o contrarreloj (el reloj corre mientras suena; acertar suma segundos, fallar o agotar el tiempo resta, por separado), tiempo por canción y pausa tras responder (0 = espera a «Siguiente»).
- **Dificultad**: opciones (2–9), canciones en juego, carátulas, qué se ve en cada opción (canción, artista, álbum) y el peso de cada criterio para las opciones falsas (al azar, mismo artista). *Puntos*: de 1000 a 100 según la rapidez, penalización por fallo, bonus por racha y premio según popularidad. *Inicio del trozo*: probabilidad de no empezar al principio.
- **Apariencia**: Oscuro, Claro, Nipatinipami (Nord) y Dinámico (tus carátulas difuminadas de fondo, cambiando cada cierto tiempo: tus discos más escuchados en ListenBrainz y/o la canción buena de cada ronda de tus partidas; difuminado, oscurecer y si se ve en la partida). Además, el fondo que se mueve con la música: bandas de frecuencia, osciloscopio o nada.
- **Avanzadas**: tu usuario de ListenBrainz (los artistas de tu top dan menos premio y más castigo, como en la app), Last.fm opcional y la copia de los ajustes (exportar e importar un JSON con todo lo de este navegador).
- **Puntuaciones**: las mejores y las últimas partidas de este navegador.

Todo se guarda en `localStorage`. Los ajustes de la versión anterior de la web se convierten la primera vez.

## Favoritas y semillas

Al acabar, **★ Guardar en favoritas** y **Compartir semilla**. Una semilla son las preguntas exactas de la partida (canciones, opciones, punto de inicio) y los ajustes que la deciden. El formato es el de la app (`dqms-semilla:` + JSON comprimido con zlib en base64url; de Deezer solo viaja el id de la pista y lo demás se pide al jugar), así que valen en las dos:

- Compartir manda un mensaje con un enlace `?s=dqms-semilla:…`: en el navegador se abre la partida; en la app se copia el mensaje y se pega en *Favoritas y semillas*.
- En *★ Favoritas y semillas* se pega el mensaje para jugarla o guardarla; las favoritas se juegan otra vez, se comparten, se renombran o se quitan (60 como mucho). Las semillas de «Mis escuchas» no llevan tu usuario.
- Los enlaces cortos de paste.rs que hace la app no se pueden leer desde el navegador (paste.rs no manda CORS): hay que pasar el mensaje entero.

## Retos

- **Retos de la app** (`dqms:CÓDIGO:proyecto:clave`): en *Multijugador → RETOS* se pegan, se ve la tabla y se juegan una vez, como en la app: la web entra en ese Firebase con un usuario anónimo por REST, se apunta antes de jugar y al final sube puntos, aciertos y cada ronda. Crearlos sigue siendo cosa de la app.
- **Retar con un enlace**: al acabar, «Retar a alguien» copia un enlace `?reto=…` con la partida entera comprimida y tu resultado en cada ronda. Quien lo abre juega lo mismo y al final ve la comparación. No necesita base de datos. Los enlaces de antes siguen valiendo.

## Ranking (opcional, con Firebase)

Si `FIREBASE_CONFIG` en `index.html` es `null`, el ranking no aparece y no se carga nada de Firebase. Para activarlo:

1. Crea un proyecto en <https://console.firebase.google.com> (el plan gratuito Spark basta).
2. *Authentication* → *Sign-in method*: activa **Google**. En *Settings → Authorized domains* añade `volteret4.github.io`.
3. *Firestore Database*: créala en modo producción y pega en *Rules* el contenido de [`firestore.rules`](firestore.rules).
4. *Configuración del proyecto* → *Tus apps* → añade una app web y copia el objeto `firebaseConfig` en `FIREBASE_CONFIG`.

Funcionamiento:

- Cada persona entra con Google (en *Multijugador → Ranking*) y elige si sus partidas son **privadas** (por defecto: no se publica nada) o **públicas**. Al pasar a privadas se borran sus puntuaciones publicadas.
- Se guarda solo la mejor puntuación de cada persona en cada tabla. Una tabla es una fuente más los ajustes que cambian la puntuación; cada reto por enlace tiene su propia tabla. Como las fuentes de Género, Década, Artistas y Éxitos ahora son las de Deezer (como en la app), sus tablas y récords empiezan de cero.
- «Mis escuchas» y las semillas no tienen ranking, pero un reto hecho con ellas sí.
- Las reglas solo dejan escribir lo propio y rechazan puntuaciones imposibles (más de 2000 por acierto: popularidad y racha juntas no pasan de ×2). Como la puntuación se calcula en el navegador, alguien con maña podría inflarla dentro de ese límite.

## App (PWA)

Se puede instalar como app (`manifest.webmanifest`, `sw.js`, iconos en `icons/`, los mismos que la app Android; la portada es `icons/portada.webp` en el tema claro y `portada-dark.webp` en los demás). La primera visita ofrece una vez instalarla: en Chrome/Edge con el botón del navegador, y en iOS o en otros navegadores de Android con los pasos a mano. Luego está en *Ajustes*. El service worker guarda solo la página y los iconos (la página va primero a la red, para que lleguen los cambios); canciones, fragmentos y carátulas siempre van por la red. Al cambiar `sw.js` sube `CACHE`.

## Enlaces

La dirección guarda la fuente para compartirla: `?user=…&period=…`, `?tag=rock,shoegaze`, `?decade=80s,90s`, `?country=spain`, `?artist=Radiohead,Queen`, `?chart=1`, `?playlist=<id>`, `?album=<id>`. Además `?s=dqms-semilla:…` (semilla) y `?reto=…` (reto).
