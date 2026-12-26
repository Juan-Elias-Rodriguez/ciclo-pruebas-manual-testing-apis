# 06 · CRUD del recurso Producto · versión mejorada

El Ticher (83 %) pidió ejecutar los casos y registrar resultados reales, desarrollar los negativos y actualizar la trazabilidad.

**Aclaración importante.** La API de tienda del ejercicio original es ficticia, así que no existe nada que ejecutar y no se inventan resultados. Se adaptó el mismo diseño al recurso `pet` de Swagger Petstore (API pública de práctica) y se ejecutó de verdad. Las evidencias están en [`../../data/petstore-crud-log.json`](../../data/petstore-crud-log.json).

## Casos ejecutados

| Caso original | Equivalente en Petstore | Evidencia | Esperado | Obtenido | Estado |
|---|---|---|---|---|---|
| TC-PROD-01 Crear | `POST /pet` con datos válidos | EV-02 | 200 y registro creado | 200, el `GET` posterior (EV-03) lo devuelve | Aprobado |
| TC-PROD-02 Consultar | `GET /pet/{id}` | EV-03, EV-05 | 200 con los datos | 200 | Aprobado |
| TC-PROD-03 Actualizar | `PUT /pet` (nombre y estado) | EV-04, EV-05 | 200 y cambios visibles | 200, cambios confirmados | Aprobado |
| TC-PROD-04 Eliminar | `DELETE /pet/{id}` | EV-06, EV-07 | 200 y luego 404 | 200 y luego 404 | Aprobado |

## Negativos

| Caso | Evidencia | Esperado | Obtenido | Estado |
|---|---|---|---|---|
| Consultar un id inexistente | EV-09 | 404 | 404 `Pet not found` | Aprobado |
| Borrar un registro ya borrado | EV-08 | 404 | 404 con cuerpo vacío | Aprobado |
| JSON malformado | EV-10 | 400 | 400 `bad input` | Aprobado |
| Identificador con texto en lugar de número | EV-11 | 400 | **500** `something bad happened` | **Falla**: error del servidor ante una entrada inválida |
| Crear sin el nombre (campo obligatorio) | EV-12 | 400 o 422 | **200**, el registro se crea | **Falla**: no se valida el campo obligatorio |

## No ejecutado

- **Sin token / precio inválido:** Petstore no usa autenticación para estas operaciones y su modelo `pet` no tiene precio, por lo que esos dos casos del diseño original no se pueden probar aquí. Siguen siendo solo diseño.

## Trazabilidad actualizada

Requisito de alta, consulta, modificación y baja → TC-PROD-01..04 → aprobados. Requisito de validación de entradas → casos negativos → 2 defectos (EV-11 y EV-12).

---
Elaborado con ayuda de Claude (IA) y revisado por el estudiante. Esta versión mejorada se hizo después de la entrega y no cambia la nota.

