# Rutas

| Método y ruta | Datos | Si sale bien | Si falla |
|---|---|---|---|
| `GET /` | — | 200 con la página completa | 500 |
| `POST /books` | `title`, `author` | 200 con la lista, y el mensaje y el formulario vacíos | 400 con solo el mensaje |
| `POST /books/{id}/status` | `status`; `rating` y `notes` al pasar a `leido` | 200 con la lista y el mensaje vacío | 400 con solo el mensaje; 404 o 409 con la lista y el mensaje |
| `DELETE /books/{id}` | — | 200 vacío | 404 vacío (el libro ya no existía); 400 si el id no es válido |
| `GET /static/…` | — | 200 con el archivo (las hojas de estilos) | 404 |

Cualquier otra ruta da 404, y un método que no corresponde, 405 con la
cabecera `Allow`. Un 500 en `GET /` responde un texto genérico; en las
acciones, el mensaje en el recuadro. El detalle va al log.

Ejemplos con curl (con la aplicación corriendo):

    curl -i http://localhost:8080/
    curl -i http://localhost:8080/books --data-urlencode 'title=Rayuela' --data-urlencode 'author=Julio Cortázar'
    curl -i http://localhost:8080/books/1/status -d 'status=leyendo'
    curl -i http://localhost:8080/books/1/status -d 'status=leido' -d 'rating=5' --data-urlencode 'notes=Muy bueno'
    curl -i -X DELETE http://localhost:8080/books/1
