# Ciclo de Pruebas Manual y Testing de APIs

Curso de Coderhouse completado en **2026**. Este repositorio reúne el certificado, las ocho entregas y una versión mejorada de cada una según las devoluciones del Ticher.

Cada carpeta tiene:

- `entregado/`: el HTML de lo que presenté en la plataforma (se entregó como Google Doc).
- `mejorado/`: la misma práctica ampliada con lo que sugirió el Ticher. Se hizo después de la entrega y no cambia la nota.

## Ejercicios

| # | Ejercicio | Nota | Carpeta |
|---|---|---|---|
| 01 | Plan de pruebas (registro de usuarios) | 97 % | [`01-plan-de-pruebas/`](01-plan-de-pruebas/) |
| 02 | Casos de prueba de login y Swagger | 89 % | [`02-casos-login-swagger/`](02-casos-login-swagger/) |
| 03 | CRUD en Petstore | 84 % | [`03-crud-petstore/`](03-crud-petstore/) |
| 04 | Reporte, métricas y trazabilidad | 93 % | [`04-reporte-metricas/`](04-reporte-metricas/) |
| 05 | Tipos de entornos | 81 % | [`05-tipos-de-entornos/`](05-tipos-de-entornos/) |
| 06 | Casos CRUD del recurso Producto | 83 % | [`06-crud-producto/`](06-crud-producto/) |
| 07 | Postman | 88 % | [`07-postman/`](07-postman/) |
| 08 | Insomnia y Swagger UI | 88 % | [`08-insomnia-swagger/`](08-insomnia-swagger/) |

Todas las prácticas eran opcionales. Las sugerencias del Ticher también lo son y no se podían reenviar.

## Contenido

| Carpeta | Qué hay |
|---|---|
| `certificado/` | Certificado del curso (PDF) |
| `data/` | Registros reales de las pruebas contra Petstore, Swagger y JSONPlaceholder |
| `07-postman/` | Colección y entorno exportados de Postman y capturas con 14 de 14 tests aprobados |
| [`NOTAS.md`](NOTAS.md) | Notas de estudio de cada ejercicio |

## Qué se ejecutó de verdad y qué es diseño

- **Ejecutado:** el CRUD y los negativos en Swagger Petstore (`03`, `06`), la matriz de `findByStatus` (`08`) y la colección de Postman (`07`). Los registros están en `data/`.
- **Solo diseño:** plan de pruebas, casos de login, reporte, entornos (`01`, `02`, `04`, `05`). No hay sistema real detrás.
- **Límites:** Petstore y JSONPlaceholder son demos públicas y compartidas, por lo que los totales y algunos comportamientos pueden cambiar. JSONPlaceholder simula las escrituras. La validación de campos JSON en Insomnia no se hizo; se cubrió con tests en Postman. No se probó importar la colección en otra instalación.

## Hallazgos de las pruebas

- `POST /pet` sin `name` devuelve 200 y crea el registro, aunque la especificación lo marca como obligatorio.
- Un `id` con texto devuelve 500 en lugar de un error de cliente.
- `findByStatus` con un estado inválido devuelve 200 con lista vacía, no un error.

## Herramientas

Postman 12.42.2, Insomnia 13.5.0 (modo local, sin cuenta) y Swagger UI.

## Uso de IA

Este trabajo se hizo con ayuda de Claude (IA), que redactó los documentos y ejecutó las herramientas en mi computadora. Yo revisé el resultado y entregué los trabajos. Los resultados de las pruebas son salidas reales de esas ejecuciones; no se inventaron.
