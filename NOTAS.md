# Notas de estudio: Ciclo de Pruebas Manual y Testing de APIs

Resumen de cada ejercicio, con la nota y lo aprendido. Elaborado con ayuda de Claude (IA) y revisado por el estudiante.

## 01 · Plan de pruebas

**Qué pedía.** Un plan para el registro de usuarios: alcance, objetivos, criterios, riesgos y cronograma.

**Lo que aprendí.** Un plan solo sirve si se puede rastrear: cada objetivo debe llevar a criterios y casos. El Ticher pidió trazabilidad, esfuerzo por actividad y una plantilla de cierre.

## 02 · Casos de login y Swagger

**Qué pedía.** Casos de prueba de un login y un GET en Swagger UI y JSONPlaceholder.

**Lo que aprendí.** Cada prioridad se justifica y cada caso tiene postcondición. Los casos límite (vacíos, formato, cuenta inactiva, intentos múltiples) son los que más fallan.

## 03 · CRUD en Petstore

**Qué pedía.** Crear, leer, actualizar y borrar un registro con evidencia.

**Lo que aprendí.** Cada paso lleva su propio ID de evidencia y el entorno compartido debe quedar limpio. Al repetirlo encontré que la API no valida el campo `name`.

## 04 · Reporte y métricas

**Qué pedía.** Reporte con métricas, defectos y trazabilidad.

**Lo que aprendí.** Una tabla de trazabilidad puede ser un extracto, pero debe decirlo. Las métricas se recalculan después de cada ciclo de correcciones.

## 05 · Tipos de entornos

**Qué pedía.** Texto de 400 a 600 palabras sobre desarrollo, pruebas, preproducción y producción.

**Lo que aprendí.** Faltaron datos enmascarados, rollback y un flujo de promoción con criterios de entrada y salida.

## 06 · CRUD de Producto

**Qué pedía.** Diseño de casos CRUD para un recurso.

**Lo que aprendí.** Un diseño sin ejecución vale menos. Lo adapté a Petstore y lo corrí; salieron dos defectos reales de validación.

## 07 · Postman

**Qué pedía.** Colección con GET y POST, variable `baseUrl` y tests.

**Lo que aprendí.** `pm.test` permite comprobar estado, encabezados y cuerpo. 200 es lectura correcta y 201 es creación. Exporté colección y entorno para poder compartirlos.

## 08 · Insomnia y Swagger UI

**Qué pedía.** Comparar herramientas y ejecutar un caso con `findByStatus`.

**Lo que aprendí.** Un solo valor no alcanza: hay que verificar todos los elementos devueltos y probar un valor inválido, que aquí no da error.
