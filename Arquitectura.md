# Arquitectura

    cmd/server/main.go        Abre la base, arma las capas, registra las rutas y levanta el servidor
    internal/handler/         Capa HTTP: reparte las rutas, lee los formularios y responde HTML
    views/                    Componentes templ (.templ) y funciones de formato
    static/                   Hojas de estilos (Pico.css y styles.css)
    logic/                    Reglas y casos de uso, sin HTTP ni base (y sus tests)
    internal/repository/      Persistencia: envuelve el código de sqlc
    internal/database/        Abre la conexión a partir de DATABASE_URL
    internal/middleware/      Middleware de logging
    db/schema/schema.sql      Definición de la tabla
    db/queries/book.sql       Consultas con anotaciones de sqlc
    requests.hurl             Prueba de las rutas
    docker-compose.yml        PostgreSQL y Hurl
    .env.example              Plantilla de las credenciales
    Makefile                  Automatización de tareas
    sqlc.yaml                 Configuración de sqlc
    base-actual.png           Diagrama de la tabla

`db/sqlc/` y los `_templ.go` se generan con `make` y no se versionan.

| Archivo | Componente | Qué es |
|---|---|---|
| `layout.templ` | `Layout` | La estructura base (`html`, `head`, `body`), con las hojas de estilos y el `<script>` de HTMX |
| `entity_form.templ` | `BookForm`, `BookFormOOB` | El formulario de alta, y su versión vacía que viaja aparte después de un alta |
| `entity_list.templ` | `BookList` | La tabla de libros (`#book-list`) con las acciones de cada fila |
| `index.templ` | `IndexPage`, `Message`, `BookListWithMessage`, `BookCreated` | La página completa, el recuadro de mensajes (`#message`) y las respuestas que llevan la lista (con el mensaje y, en un alta, el formulario vacío) |

Cómo se relacionan las piezas (la flecha es "usa a"):

    navegador (HTMX) ──HTTP──> handler ──> logic <── repository ──> sqlc ──> PostgreSQL
                                  │          ▲
                                  └──> views ┘

`logic` está en el centro y no importa ningún otro paquete del proyecto:
declara la interfaz `BookRepository` con lo que necesita y `repository` la
implementa. `cmd/server/main.go` es el único que conoce todas las piezas.
