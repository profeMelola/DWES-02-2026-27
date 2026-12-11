# Simulacro de examen · BibliotecaJDBC · Solución

Parte del proyecto con la solución del examen de la 1ª evaluación: `ejemplares` en todas las capas, Prestar y el filtro ampliado (`titulo`, `limite`, `orden`, `soloClasicos`). Si en tu solución algún nombre es distinto (la firma de `buscar`, la excepción de Prestar...), adapta los fragmentos.

---

## Ejercicio 1. Devolución de libros

Es Prestar al revés: **suma** en lugar de restar, y la regla pone un **techo** (99) en lugar de un suelo (0).

### 1. Excepción de negocio

`exception/LimiteEjemplaresException.java`

```java
package es.daw.bibliotecajdbc.exception;

/** Regla de negocio: un libro no puede superar el máximo de ejemplares. */
public class LimiteEjemplaresException extends RuntimeException {

    public LimiteEjemplaresException(String titulo, int maximo) {
        super("No se puede devolver " + titulo + ": ya tiene el máximo de " + maximo + " ejemplares");
    }
}
```

### 2. Servicio

`service/LibroService.java`

```java
    /** Máximo de ejemplares por libro. Coincide con el @Max de LibroDto. */
    public static final int MAX_EJEMPLARES = 99;

    public Libro devolver(String isbn) {
        Libro libro = buscarPorIsbn(isbn);   // 404 si no existe

        // Regla de negocio: se comprueba ANTES de sumar
        if (libro.getEjemplares() >= MAX_EJEMPLARES) {
            throw new LimiteEjemplaresException(libro.getTitulo(), MAX_EJEMPLARES);
        }

        libro.setEjemplares(libro.getEjemplares() + 1);
        libroRepository.update(libro);
        return libro;
    }
```

`buscarPorIsbn` devuelve el libro completo, con id y autor, así que `update` tiene todo lo que necesita.

### 3. Controlador

`controller/LibroController.java`

```java
    @PostMapping("/devolver/{isbn}")
    public String devolver(@PathVariable String isbn,
                           RedirectAttributes redirectAttributes) {
        try {
            Libro libro = libroService.devolver(isbn);
            redirectAttributes.addFlashAttribute("mensaje",
                    "Devuelto " + libro.getTitulo() + ". Ahora tiene " + libro.getEjemplares() + " ejemplares");
        } catch (LimiteEjemplaresException e) {
            redirectAttributes.addFlashAttribute("error", e.getMessage());
        }
        return "redirect:/libros";   // PRG: F5 no vuelve a sumar
    }
```

`mensaje` y `error` ya los pinta el fragmento `alertas` de `layout.html`.

### 4. Vista

`templates/libros/lista.html`. En la cabecera, una columna más:

```html
<th class="col-accion">Devolver</th>
```

Celda de ejemplares, con Agotado y Completo:

```html
<td>
    <span th:if="${l.ejemplares == 0}" class="badge bg-danger">Agotado</span>
    <span th:if="${l.ejemplares == 99}" class="badge bg-success">Completo</span>
    <span th:if="${l.ejemplares > 0 and l.ejemplares < 99}" th:text="${l.ejemplares}">3</span>
</td>
```

Botón en cada fila:

```html
<td>
    <form th:action="@{/libros/devolver/{isbn}(isbn=${l.isbn})}" method="post">
        <button type="submit" class="btn btn-outline-success btn-sm" title="Devolver">
            <i class="bi bi-arrow-return-left"></i>
        </button>
    </form>
</td>
```

### Qué explicar al corregir

- **Dos validaciones distintas con el mismo 99.** El `@Max(99)` de `LibroDto` protege el formulario de alta y edición. La regla del servicio protege la acción Devolver, que no pasa por el DTO. Una no sustituye a la otra.
- **La regla va en el servicio, no en la vista ni en el controlador.** Ocultar o desactivar el botón no es validar: una petición POST se puede lanzar sin pulsarlo.
- **Comprobar antes de sumar, y con `>=`.** Si se suma primero y luego se comprueba, hay que deshacer el cambio.
- **El `th:if` cambia de condición.** Agotado era "si hay 0"; Completo es "si se llega al máximo". Hay que pensarlo, no copiarlo.
- **PRG.** Sin `redirect:`, F5 reenvía el POST y suma otra vez.

---

## Ejercicio 2. Filtro de disponibilidad

### 1. DTO del filtro

`dto/FiltroLibrosDto.java`, junto a `soloClasicos`:

```java
    private boolean soloDisponibles;
```

Un `boolean` primitivo: si la casilla no se marca, vale `false` y no hay que comprobar `null`.

### 2. Vista

`templates/fragments/filtro-libros.html`. Casilla nueva, copiando el patrón de Solo clásicos:

```html
  <div class="col-md-3 d-flex align-items-center" style="padding-top: 2rem;">
    <div class="form-check">
      <input type="checkbox" th:field="*{soloDisponibles}" class="form-check-input">
      <label class="form-check-label" th:for="${#ids.prev('soloDisponibles')}">
        Solo disponibles
      </label>
    </div>
  </div>
```

Opción nueva en el desplegable de orden:

```html
      <option value="fecha">Fecha</option>
      <option value="titulo">Título</option>
      <option value="ejemplares">Ejemplares</option>
```

`th:field` ya se encarga de conservar la casilla marcada y la opción elegida.

### 3. Servicio

`service/LibroService.java`, en el stream del filtro:

```java
        // Solo disponibles: al menos un ejemplar
        .filter(l -> !filtro.isSoloDisponibles() || l.getEjemplares() > 0)
```

Y en la elección del `Comparator`:

```java
    private Comparator<Libro> comparador(String orden) {
        return switch (orden == null ? "fecha" : orden) {
            case "titulo" -> Comparator.comparing(Libro::getTitulo);
            case "ejemplares" -> Comparator.comparing(Libro::getEjemplares)
                    .reversed()                          // de más a menos
                    .thenComparing(Libro::getTitulo);    // desempate alfabético
            default -> Comparator.comparing(Libro::getFechaPublicacion).reversed();
        };
    }
```

El orden de las operaciones del stream no cambia: **filtrar → ordenar → `limit`**.

### Qué explicar al corregir

- **Dónde va el `reversed()`.** Si se pone al final, `comparing(ejemplares).thenComparing(titulo).reversed()`, invierte también el desempate y los títulos salen de la Z a la A. Tiene que ir justo detrás del criterio que se quiere invertir.
- **Por qué hace falta desempate.** Hay tres libros con 4 ejemplares. Sin `thenComparing`, con Mostrar 3 el tercero puede ser cualquiera de ellos: el resultado no es determinista.
- **`limit` después de ordenar.** Si se limita antes, se cogen los 3 primeros de la tabla y luego se ordenan, no los 3 con más ejemplares.
- **La condición del filtro opcional.** `!activo || condición` deja pasar a todos cuando la casilla no está marcada. Es el mismo patrón que `autorId == null || ...` del filtro original.

---

## Pruebas para la corrección en común

| Prueba | Resultado esperado |
|---|---|
| Devolver Rayuela | Pasa de 5 a 6, con mensaje de éxito |
| F5 después de devolver | No vuelve a sumar |
| Editar un libro a 99 | Aparece Completo |
| Devolver ese libro | Mensaje de error y sigue en 99 |
| Editar un libro a 100 | Error junto al campo (es el `@Max`, no la regla de Devolver) |
| Solo disponibles | 18 de 21 libros. Desaparecen Los hijos muertos, Todos los fuegos el fuego y Los santos inocentes |
| Ordenar por Ejemplares + Mostrar 3 | Cien años de soledad (6), Rayuela (5), Cinco horas con Mario (4) |
| Ordenar por Ejemplares, con el `reversed()` al final | Mismo orden por ejemplares, pero en los empates salen Nada, La casa de los espíritus y Cinco horas con Mario: el desempate está invertido |
| Solo disponibles + Solo clásicos | Solo los clásicos con ejemplares |
