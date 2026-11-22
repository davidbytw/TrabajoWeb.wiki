# Reglas y datos

## Reglas del dominio

- Título y autor son obligatorios: se guardan sin los espacios de los bordes,
  no pueden quedar vacíos y tienen como máximo 255 caracteres.
- Todo libro nuevo empieza en `no_leido`.
- Transiciones permitidas: `no_leido → leyendo`, `no_leido → leido`,
  `leyendo → leido` y `leido → leido` (relectura). Cualquier otra responde 409.
- Al pasar a `leido` el puntaje (1 a 5) es obligatorio, las notas son
  opcionales y la fecha de lectura la pone el sistema (el día de hoy).
- **Lo volví a leer** reemplaza la fecha, el puntaje y las notas anteriores: se
  guarda una sola lectura por libro.
- En `no_leido` y `leyendo` no se aceptan puntaje ni notas (400).

## El modelo de datos

Una única tabla, `book`, donde cada fila es un libro. No cambió respecto de la
entrega anterior.

![Tabla book](https://raw.githubusercontent.com/davidbytw/TrabajoWeb/refs/heads/tp6/base-actual.png)

| Columna | Tipo | Nulo |
|---|---|---|
| `id` | `SERIAL` (PK) | no |
| `title` | `VARCHAR(255)` | no |
| `author` | `VARCHAR(255)` | no |
| `status` | `VARCHAR(20)`, por defecto `no_leido` | no |
| `read_date` | `DATE` | sí |
| `rating` | `INTEGER` | sí |
| `notes` | `TEXT` | sí |

Restricciones (`CHECK` con nombre, en `db/schema/schema.sql`): título y autor
no pueden ser solo espacios (`book_title_not_blank`, `book_author_not_blank`),
el estado es uno de los tres (`book_status_valid`), el puntaje va de 1 a 5
(`book_rating_range`) y, en `leido`, fecha y puntaje son obligatorios, mientras
que en los otros estados fecha, puntaje y notas quedan vacíos
(`book_finished_fields`).
