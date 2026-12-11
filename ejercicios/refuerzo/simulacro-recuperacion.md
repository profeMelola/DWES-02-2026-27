# Simulacro de examen · BibliotecaJDBC

**Tiempo: 45 minutos para los dos ejercicios. Empieza por el ejercicio 1.**

> El examen es más del doble que esto y, con estos dos ejercicios del simulacro, la puntuación rondaría los 4 puntos.

## Normas

- Se trabaja sobre el proyecto **BibliotecaJDBC con la solución del examen** de la 1ª evaluación.
- Sin internet ni IA. Se pueden usar proyectos, apuntes y fuentes en local.
- Cada ejercicio se implementa en las capas que correspondan, siguiendo los patrones trabajados en clase y usando el máximo nivel de componentes de Spring vistos. No basta con que funcione: debe estar bien desarrollado.
- El proyecto debe compilar y arrancar. Si una parte no compila, coméntala.

---

## Ejercicio 1. Devolución de libros (no deberías emplear más de media hora)

La biblioteca quiere registrar las devoluciones desde el listado de libros.

- Cada fila del listado incluye un botón **Devolver**, que ejecuta `POST /libros/devolver/{isbn}` y **suma un ejemplar** al libro.
- Si la devolución se realiza, el listado muestra un mensaje de éxito con los ejemplares que tiene ahora el libro.
- Un libro no puede tener **más de 99 ejemplares**. Debe validarse como regla de negocio en el servidor (LimiteEjemplaresException). Si se incumple, el listado muestra un mensaje de error y los ejemplares no cambian.
- Si un libro tiene 99 ejemplares, en su columna se muestra **Completo**. El botón Devolver sigue activo.

**Comprueba que:**

- Al devolver Rayuela, pasa de 5 a 6 ejemplares y aparece el mensaje.
- Al pulsar F5 después de devolver, no se vuelve a sumar.
- Si editas un libro y le pones 99 ejemplares, aparece Completo; si pulsas Devolver, sale el mensaje de error y sigue en 99.

---

## Ejercicio 2. Filtro de disponibilidad

Amplía el filtro del listado de libros. El filtrado se hace en `LibroService` con API Stream, y el formulario conserva los valores elegidos.

- **Solo disponibles:** casilla que muestra solo los libros con al menos un ejemplar.
- **Ordenar por:** añade la opción **Ejemplares**, de más a menos. Si dos libros tienen los mismos ejemplares, se ordenan por título.

**Comprueba que:**

- Con Solo disponibles se muestran 18 libros: desaparecen Los hijos muertos, Todos los fuegos el fuego y Los santos inocentes.
- Con Ordenar por Ejemplares y Mostrar 3 salen, en este orden, Cien años de soledad, Rayuela y Cinco horas con Mario.
- Al filtrar, la casilla y el orden elegidos se conservan.
