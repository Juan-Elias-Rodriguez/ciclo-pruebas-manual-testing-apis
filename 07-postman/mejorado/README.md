# 07 · Postman · versión mejorada

El Ticher (88 %) pidió un test de `Content-Type`, documentar los encabezados del POST, exportar la colección y el entorno, explicar los códigos 200 y 201 y sumar un caso negativo y un control de persistencia.

Todo se ejecutó en Postman 12.42.2 sobre la colección **Pruebas API Proyecto**, con la variable `{{baseUrl}}` del entorno **Entorno JSONPlaceholder**.

## Resultado

**Runner: 14 de 14 tests aprobados** (ver [`capturas/P5-runner-14-de-14.jpg`](../capturas/P5-runner-14-de-14.jpg)).

| Request | Tests | Captura |
|---|---|---|
| GET Obtener post 1 | 4: estado 200, claves `userId`, `id`, `title`, `body`, `Content-Type` JSON, tipos de dato | [P2](../capturas/P2-get-4-tests-ok.jpg) |
| POST Crear post | 5: estado 201, datos devueltos e id numérico, `Content-Type: application/json` en el envío y en la respuesta, `Location` termina en `/posts/101` | [P1](../capturas/P1-post-5-tests-ok.jpg) |
| GET Post inexistente (`/posts/99999`) | 3: estado 404, respuesta JSON, cuerpo `{}` | [P3](../capturas/P3-404-3-tests-ok.jpg) |
| GET Control de persistencia (`/posts/101`) | 2: estado 404, cuerpo `{}` | [P4](../capturas/P4-persistencia-2-tests-ok.jpg) |

## Por qué 200 y 201

`GET` devuelve **200 OK**: la lectura funcionó y el recurso viene en el cuerpo. `POST` devuelve **201 Created**: además de funcionar, se creó un recurso nuevo, y el encabezado `Location` indica dónde está.

## Encabezados del POST

Se envía `Content-Type: application/json` para que el servidor interprete el cuerpo como JSON. Un test lo comprueba en la propia petición.

## Persistencia

JSONPlaceholder **simula** las escrituras: el POST responde 201 con id 101, pero el `GET /posts/101` posterior da 404. El cuarto request deja documentado ese comportamiento con un test.

## Exportación

Archivos exportados desde Postman y guardados aquí:

- [`../pruebas-api-proyecto.postman_collection.json`](../pruebas-api-proyecto.postman_collection.json) (Collection v2.1)
- [`../entorno-jsonplaceholder.postman_environment.json`](../entorno-jsonplaceholder.postman_environment.json)

Se importan desde Postman con **Import** y al elegir el entorno todo funciona igual. La importación en otra instalación no se probó.

---
Elaborado con ayuda de Claude (IA) y revisado por el estudiante. Esta versión mejorada se hizo después de la entrega y no cambia la nota.

