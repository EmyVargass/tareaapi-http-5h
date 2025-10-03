# Tarea HTTP CRUD API

## Requisitos
- Node.js 18+

## Ejecución
1. Instalar dependencias: `npm i express cors`
2. Ejecutar el servidor: `node index.js`
3. La API estará disponible en `http://localhost:3000`


## Endpoints de la API /productos

| Método | Ruta | Éxito (2xx) | Errores (4xx/5xx) | Notas |
| :--- | :--- | :--- | :--- | :--- |
| GET | /productos | 200 lista | 400 filtros inválidos | filtros: minPrecio, maxPrecio, activo |
| GET | /productos/:id | 200 item | 404 no encontrado | |
| POST | /productos | 201 creado | 422 validación | header Location con URL del recurso |
| PUT | /productos/:id | 200 actualizado / 201 creado | 422 validación | reemplazo completo; idempotente |
| PATCH | /productos/:id | 200 actualizado | 404/422 | parcial (solo claves válidas) |
| DELETE | /productos/:id | 204 sin contenido | 404 no encontrado | idempotente |


## Idempotencia

La idempotencia se refiere a la propiedad de que una operación, al ser ejecutada múltiples veces, produce el **mismo resultado** que si se hubiera ejecutado una sola vez.

* **PUT y DELETE son Idempotentes:**
    * Un **PUT** repetido siempre resultará en el mismo recurso actualizado (200) o creado (201 una sola vez, luego 200).
    * Un **DELETE** repetido siempre resultará en el recurso eliminado (204 la primera vez, luego 404 las veces siguientes, pero el estado final es "no existe").
* **POST no es Idempotente:**
    * [cite_start]Cada llamada **POST** crea un recurso nuevo con un ID único, cambiando el estado del servidor cada vez (puede crear múltiples recursos)[cite: 69].