# 03 · CRUD en Petstore · versión mejorada

Mejoras pedidas por el Ticher (84 %): un ID de evidencia por paso, registro completo de cada petición y confirmar que el entorno queda limpio.

Se ejecutó el flujo completo de nuevo contra `https://petstore.swagger.io/v2` el 26/12/2026 (01:43 UTC) con un id propio (`7700112244`). Cada paso tiene método, URL, encabezados, cuerpo, estado, tipo de contenido y respuesta en [`../../data/petstore-crud-log.json`](../../data/petstore-crud-log.json).

## Evidencias

| ID | Paso | Petición | Estado | Hora |
|---|---|---|---|---|
| EV-01 | Precondición: el id no existe | GET `/pet/7700112244` | 404 | 01:43:50.249 UTC |
| EV-02 | Create | POST `/pet` | 200 | 01:43:50.417 UTC |
| EV-03 | Read tras Create | GET `/pet/7700112244` | 200 | 01:43:50.600 UTC |
| EV-04 | Update (nombre y estado) | PUT `/pet` | 200 | 01:43:50.771 UTC |
| EV-05 | Read tras Update | GET `/pet/7700112244` | 200 | 01:43:50.937 UTC |
| EV-06 | Delete | DELETE `/pet/7700112244` | 200 | 01:43:51.110 UTC |
| EV-07 | Read tras Delete | GET `/pet/7700112244` | 404 | 01:43:51.276 UTC |
| EV-08 | Delete repetido | DELETE `/pet/7700112244` | 404 | 01:43:51.447 UTC |
| EV-09 | NEG: id inexistente | GET `/pet/99999999999` | 404 | 01:43:51.627 UTC |
| EV-10 | NEG: JSON malformado | POST `/pet` | 400 | 01:43:51.793 UTC |
| EV-11 | NEG: id con texto | POST `/pet` | 500 | 01:43:51.961 UTC |
| EV-12 | NEG: sin nombre | POST `/pet` | 200 | 01:43:52.128 UTC |
| EV-13 | Limpieza del caso sin nombre | DELETE `/pet/7700112266` | 200 | 01:43:52.296 UTC |
| EV-14 | Verificación de limpieza (id 7700112266) | GET `/pet/7700112266` | 404 | 01:43:52.462 UTC |
| EV-15 | Verificación de limpieza (id 7700112244) | GET `/pet/7700112244` | 404 | 01:43:52.637 UTC |

## Qué se observó

- Flujo CRUD completo correcto: crear (200), leer (200), actualizar nombre y estado (200), leer con los cambios (200), borrar (200) y leer de nuevo (404).
- Borrar dos veces: el segundo `DELETE` devuelve 404 con cuerpo vacío y sin `Content-Type` (EV-08).
- Id inexistente: 404 con `Pet not found` (EV-09). JSON malformado: 400 `bad input` (EV-10). `id` con texto: 500 `something bad happened` (EV-11), un error del servidor ante una entrada del cliente.
- **Hallazgo:** un `POST /pet` sin el campo `name`, que la especificación marca como obligatorio, devuelve 200 y crea el registro (EV-12). La API no valida ese campo.
- **Entorno limpio:** se borró el registro creado en EV-12 (EV-13) y las verificaciones EV-14 y EV-15 confirman 404 para los dos ids usados.

No se usaron credenciales: esta API de demostración no las pide para estas operaciones. Es un servicio compartido, así que cualquier resultado puede variar con el tiempo.

---
Elaborado con ayuda de Claude (IA) y revisado por el estudiante. Esta versión mejorada se hizo después de la entrega y no cambia la nota.
