# La página

Todo pasa en `http://localhost:8080/`: arriba el recuadro de mensajes (vacío si
no hay ninguno) y el formulario para agregar un libro, y abajo la tabla con los libros, ordenados por título (o un mensaje, si
todavía no hay ninguno). Ninguna acción recarga la página.

| Estado | Acciones de la fila |
|---|---|
| No leído | **Empezar a leer**; **Marcar como leído** (con puntaje y notas); **Borrar** |
| Leyendo | **Marcar como leído** (con puntaje y notas); **Borrar** |
| Leído | **Lo volví a leer** (puntaje y notas nuevos, fecha de hoy); **Borrar** |

- Después de un alta, la lista se actualiza y el formulario queda vacío.
- **Borrar** pide confirmación ("¿Estás seguro de que querés borrarlo?") y la
  fila desaparece.
- Si una acción falla (por ejemplo, un título de puros espacios), el mensaje
  aparece en el recuadro y lo escrito queda en el formulario; la lista no se
  toca. Si se cae la base con la página abierta, el recuadro muestra "error
  interno del servidor" y la página queda como estaba.
- El formulario de puntaje y notas aparece plegado (`<details>`); el puntaje se
  elige de una lista del 1 al 5.
- Las columnas Fecha de lectura, Puntaje y Notas muestran "Sin fecha", "Sin
  puntaje" o "Sin notas" cuando no hay dato.

**Limitación conocida:** al borrar el último libro, la fila desaparece pero queda
la tabla vacía, sin el mensaje "Todavía no cargaste ningún libro.", hasta que
se recarga la página. La respuesta del borrado es vacía y solo saca la fila; el
servidor no vuelve a dibujar la lista. Por lo mismo, un borrado no limpia el
recuadro de mensajes: si había un mensaje, queda hasta el próximo alta o cambio
de estado.

**Si HTMX no carga** (sin internet o con la CDN caída), la página se ve normal
pero no funciona: ninguna acción guarda, cambia ni borra nada.
