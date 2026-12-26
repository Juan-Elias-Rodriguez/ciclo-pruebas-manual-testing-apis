# 08 · Insomnia y Swagger UI · versión mejorada

Mejoras pedidas por el Ticher (88 %): probar más valores de `status` y verificar todos los elementos devueltos, en lugar de un solo caso.

## Matriz de casos `GET /pet/findByStatus`

Ejecutado el 26/12/2026 (01:44 UTC) contra `https://petstore.swagger.io/v2`. La columna "Obtenido" resume **todos** los elementos de la respuesta, no solo el primero. Los totales pertenecen a una demo compartida y cambian con el tiempo.

| Entrada `status` | Esperado | Obtenido | HTTP | Total | Estado |
|---|---|---|---|---|---|
| `available` | 200, todos available | todos `available` | 200 | 634 | Coincide |
| `pending` | 200, todos pending | todos `pending` | 200 | 2 | Coincide |
| `sold` | 200, todos sold | todos `sold` | 200 | 21 | Coincide |
| `foo` | error 4xx (supuesto) | lista vacía | 200 | 0 | No coincide con lo esperado |
| `available,sold` | 200, solo available y sold | mezcla: sold 21, available 634 | 200 | 655 | Coincide |

La entrada inválida `foo` **no produce un error**: la API devuelve 200 con una lista vacía. Es un comportamiento a documentar, porque un cliente no puede distinguir "estado inválido" de "sin resultados". Con `available,sold` el total (655) coincide con la suma de 634 + 21.

## Cuándo usar Postman, Insomnia o Swagger UI

| Escenario | Herramienta | Motivo |
|---|---|---|
| Explorar una API nueva con su especificación | Swagger UI | Genera los formularios desde el contrato y no hay que configurar nada. |
| Colección reutilizable con tests y ejecución en lote | Postman | Probado en este curso: 4 requests con 14 tests y Runner (ver `07-postman`). |
| Peticiones rápidas con variables de entorno | Insomnia | Interfaz liviana y funciona sin cuenta en modo Scratch Pad. |

## Encabezados y condiciones de validez

Para `GET /posts` en JSONPlaceholder la respuesta es válida si el estado es 200, el `Content-Type` es `application/json; charset=utf-8` y el cuerpo es un arreglo de objetos con `userId`, `id`, `title` y `body`.

## Comprobación contra JSONPlaceholder (misma sesión)

| Petición | HTTP | Content-Type | Location |
|---|---|---|---|
| GET /posts/1 | 200 | `application/json; charset=utf-8` |  |
| GET /posts/99999 | 404 | `application/json; charset=utf-8` |  |
| POST /posts | 201 | `application/json; charset=utf-8` | https://jsonplaceholder.typicode.com/posts/101 |
| GET /posts/101 (persistencia tras el POST) | 404 | `application/json; charset=utf-8` |  |
| GET /posts (lista) | 200 | `application/json; charset=utf-8` |  |

`POST /posts` devuelve 201 con el id 101, pero la API simula la creación: el `GET /posts/101` posterior responde 404.

## Lo que no se hizo

La validación de campos JSON con un script dentro de Insomnia queda pendiente: el mismo control se ejecutó con tests en Postman (`07-postman`).

---
Elaborado con ayuda de Claude (IA) y revisado por el estudiante. Esta versión mejorada se hizo después de la entrega y no cambia la nota.
