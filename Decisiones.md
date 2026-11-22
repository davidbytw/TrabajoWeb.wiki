# Decisiones

## La página con HTMX

**Las respuestas son pedazos de HTML.** `GET /` devuelve la página completa;
las acciones devuelven solo lo que cambia. La lista vive en
`<section id="book-list">`, y el alta y el cambio de estado la reemplazan
entera (`hx-target="#book-list"`, `hx-swap="outerHTML"`): el servidor responde
la sección con el mismo `id`, así el próximo reemplazo la vuelve a encontrar.
Se reemplaza la lista completa, y no solo la fila nueva, para que quede
ordenada por título.

**HTMX desde la CDN, con `integrity`.** No se puede servir localmente por los
criterios de entrega, así que se carga desde la CDN con `integrity`, que
verifica que el archivo no fue alterado: si no coincide, el navegador no lo
ejecuta. La versión es la 4.0.0, fija en la dirección.

**Solo HTMX, sin redirecciones.** Las acciones ya no usan el patrón
Post/Redirect/Get de la entrega anterior: el servidor responde el pedazo
directamente. Los formularios no tienen `method` ni `action`: el pedido lo arma
HTMX con `hx-post`, así que la página depende de que HTMX cargue (ver
[[La página]]).

**El formulario vacío viaja aparte.** En un alta, el destino principal
(`#book-list`) recibe solo la lista; además, en la misma respuesta viajan el
formulario vacío y el recuadro de mensajes vacío con `hx-swap-oob="true"`, y
HTMX los pone en el lugar de `#book-form` y `#message`. Así los campos quedan limpios para el próximo libro sin escribir
JavaScript. El `id` va solo en el contenedor `<div id="book-form">`, no en el
`<form>`: con el mismo `id` en los dos, HTMX reemplazaría ambos. Si el alta
falla, el formulario no viaja y lo escrito queda en los campos.

**Los errores van en un recuadro aparte.** La página tiene un
`<div id="message">` vacío arriba del formulario. Ante un dato inválido (400) o
un error interno (500), el servidor responde solo ese recuadro con el mensaje y
`hx-swap-oob="true"`. Como la respuesta no trae nada para el destino principal,
HTMX deja la lista y el formulario como estaban y cambia solo el recuadro: un
error, aunque se caiga la base, nunca borra la tabla. Desde una ventana que
quedó desactualizada, un cambio de estado no permitido (409) o sobre un libro
que ya no existe (404) responde además la lista real, con los botones que
corresponden. El alta y el cambio de estado que salen bien mandan el recuadro
vacío, así que el mensaje anterior desaparece.

**El borrado responde 200 vacío.** `DELETE /books/{id}` responde 200 sin cuerpo
y el botón usa `hx-target="closest tr"` y `hx-swap="outerHTML"`: la fila se
reemplaza por nada y desaparece. No se usa 204 porque HTMX no reemplaza nada
ante un 204 y la fila quedaría. Si el libro ya no existía (por ejemplo, se
borró desde otra ventana), responde 404, también vacío: la fila se saca igual,
que es el resultado buscado.

**200 en el alta y en el borrado.** El código describe el resultado de cada
pedido: el alta responde la lista (no "el libro creado", por eso no 201) y el
borrado no tiene contenido.

**La página solo ofrece lo que las reglas permiten.** Cada fila muestra solo los
cambios de estado permitidos, preguntándole a `logic.CanTransition`, la misma
función que usa el servicio. El servidor valida igual: alguien puede mandar el
pedido a mano o desde una ventana desactualizada. Lo mismo con `required` y
`maxlength`: ayudan, pero las reglas que valen son las de `logic`.

**Escape automático.** templ escapa todo lo que se muestra entre `{ }`: un
título como `<script>…</script>` se ve como texto y no se ejecuta (XSS).

**Pico.css servido por la aplicación.** El estilo es Pico.css 2.1.1 *classless*
(formato a las etiquetas de HTML sin clases), variante fluida y color *lime*,
con modo claro fijo (`data-theme="light"`) y una fuente con serifa en
`static/styles.css`. A diferencia de HTMX, es una hoja de estilos: se sirve
desde `static/` con `http.FileServer`, con la versión fija en el repositorio.

## Arquitectura

**Se mantienen las capas aunque el enunciado describa al handler llamando a
sqlc.** El enunciado pide volver a consultar la lista y borrar "con el método
Delete... de sqlc". Hacemos exactamente eso, pero a través de las capas: el
handler llama al servicio (`logic`), el servicio al repositorio y el
repositorio a `ListBooks`, `CreateBook` y `DeleteBook` de sqlc. Es una decisión
de buen diseño: las reglas (validación, transiciones, fecha de lectura,
concurrencia) siguen en un solo lugar y con sus tests, y la presentación cambió
sin tocarlas. Un handler que depende directamente de sqlc es justamente la
dependencia que se quiere evitar. **Las dependencias apuntan hacia adentro:**
`logic` no conoce ni HTTP ni la base; declara la interfaz `BookRepository` y
`repository` la implementa. **Inyección por constructor:** `main.go` crea el
repositorio y se lo pasa al servicio (`logic.NewBookService`), y el servicio al
handler (`handler.NewBookHandler`). Por eso los tests de `logic` usan un
repositorio falso, sin base.

**Un único handler reparte las rutas.** `BookHandler.ServeHTTP` está registrado
en `/` y recibe todo lo que no es `/static/`: `/` solo con GET, `/books` solo
con POST, `/books/{id}` solo con DELETE y `/books/{id}/status` solo con POST.
Cualquier otra ruta da 404 (el patrón `/` del mux atrapa todas las rutas).

**Componentes.** Cada archivo de `views/` tiene una responsabilidad: el layout,
el formulario, la lista y la página. `Layout` recibe su contenido como un
`templ.Component`; `BookListWithMessage` y `BookCreated` componen la lista, el
mensaje y el formulario con `@`, así cada handler escribe una sola respuesta. Las
funciones de formato están en `views/format.go`.

**Apagado ordenado.** Con `Ctrl+C` (o `SIGTERM`), el servidor deja de aceptar
pedidos, espera hasta 10 segundos a los que están en curso y `run` vuelve
normalmente, así se ejecuta `defer db.Close()`. `main` llama a `run() error` en
vez de usar `log.Fatal` adentro, porque `log.Fatal` no ejecuta los `defer`.

## Reglas y datos

**Una sola tabla.** `book` guarda el libro y su lectura en la misma fila: cada
libro tiene una sola lectura. Separarlas queda para una versión futura.

**Validación en dos barreras.** `logic` valida y arma el mensaje claro (400), y
la tabla tiene un `CHECK` con nombre para cada regla, por si algo pasara sin
validar.

**Un tipo de error por clase de respuesta.** Las reglas son errores del tipo
`*logic.ValidationError` (400) y los conflictos, `*logic.ConflictError` (409).
El handler elige el código con `errors.As`, sin conocer la lista de reglas.

**Concurrencia en el cambio de estado.** El servicio lee el estado, valida la
transición y escribe con un `UPDATE` condicional (`WHERE id = $1 AND status =
$6`, en `db/queries/book.sql`): si otro pedido cambió el estado en el medio, no
se actualiza nada y se responde 409. La espera entre dos `UPDATE` sobre la
misma fila la resuelve PostgreSQL, sin bucles en nuestro código.

**El 404 sale de la misma operación.** `UpdateBookStatus` y `DeleteBook`
devuelven la fila que tocaron (`RETURNING *`); si no tocaron ninguna, el
repositorio lo traduce a "libro no encontrado". No hace falta consultar antes.

**Los NULL y los formularios.** `read_date`, `rating` y `notes` pueden ser
`NULL`; en `logic` son punteros y la vista pregunta si existen antes de
mostrarlos. Los formularios mandan texto: el handler convierte el puntaje a
número y los campos vacíos en "sin dato" (`nil`).

**Fecha de lectura.** La pone el sistema con el día de hoy:
el `Makefile` ejecuta la aplicación con `TZ=America/Argentina/Buenos_Aires` (y
el binario incluye las zonas horarias). Se guarda como la medianoche UTC de ese
día y se muestra en UTC, para que no aparezca un día menos.

## Ejecución y pruebas

**La aplicación corre en la máquina; la base, en Docker.** `make run-app`
compila y ejecuta el binario, que se conecta a PostgreSQL por el puerto
publicado del contenedor. Las credenciales están en el `.env`, que leen
`docker-compose.yml` y el `Makefile`; se versiona la plantilla `.env.example`
y `make` crea el `.env` la primera vez sin pisar uno existente.

**Espera por `healthcheck`.** El `schema.sql` se aplica desde
`/docker-entrypoint-initdb.d/` al inicializar el volumen, y el `healthcheck`
usa `pg_isready -h 127.0.0.1`: mientras se aplica el esquema la base solo
escucha en el socket local, así que exigir TCP garantiza que el esquema ya
está. `docker compose up --wait` espera a ese `healthcheck`.

**`Ctrl+C` y las tareas posteriores.** La receta de `run-app` usa `trap` para
correr las tareas posteriores al salir de cualquier forma (el de `INT` hace
falta porque `/bin/sh` no ejecuta el de `EXIT` cuando lo corta una señal). La
limpieza corre con `setsid`, en otra sesión, para que otro `Ctrl+C` no la corte.

**Hurl desde Docker, con la red de la máquina.** El servicio `hurl` usa
`network_mode: host` para que `localhost:8080` sea la aplicación, que corre en
la máquina. Su primer pedido se reintenta cada medio segundo, hasta 20 veces,
mientras la aplicación arranca: una consulta periódica con pausa y límite, sin
espera activa.

**Código generado con la versión del `go.mod`.** `db/sqlc` y los `_templ.go` no
se versionan: `make` los genera desde `db/schema`, `db/queries` y `views/`. El
generador de templ se ejecuta con `go run` en la misma versión que la
biblioteca del `go.mod`, que el `Makefile` lee con `go list -m`.
