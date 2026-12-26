# 05 · Tipos de entornos · versión mejorada

Mejoras pedidas por el Ticher (81 %).

## Comparación

| Entorno | Estabilidad | Datos permitidos | Usuarios | Riesgos | Pruebas típicas |
|---|---|---|---|---|---|
| Desarrollo | Baja | Ficticios | Desarrolladores | Cambios constantes | Unitarias |
| Pruebas (QA) | Media | Ficticios o enmascarados | Equipo de QA | Datos desactualizados | Funcionales, regresión, API |
| Preproducción | Alta | Copia enmascarada de producción | QA y negocio | Diferencias con producción | Rendimiento, aceptación |
| Producción | Máxima | Reales | Usuarios finales | Impacto directo | Monitoreo y humo |

## Datos sensibles

En los entornos de prueba nunca se usan datos personales reales: se enmascaran o se generan datos ficticios.

## Dependencias, configuración y reversa

Cada entorno documenta versiones, variables y servicios externos. Antes de promover se define el procedimiento de **rollback**: volver a la versión anterior y revertir los cambios de base de datos.

## Flujo de promoción

Desarrollo → Pruebas → Preproducción → Producción. Para pasar de una etapa a otra se pide: todos los casos críticos aprobados, cero defectos críticos abiertos y la aprobación de quien corresponda.

## Ejemplo de defecto completo

Se reproduce en Pruebas, se guarda la evidencia, se corrige en Desarrollo, se promueve nuevamente y se valida en Pruebas y Preproducción antes de producción. Decisión: si el defecto es de alto impacto y reproducible, se corrige antes de salir; si es de bajo impacto y costoso, se acepta con riesgo documentado.

---
Elaborado con ayuda de Claude (IA) y revisado por el estudiante. Esta versión mejorada se hizo después de la entrega y no cambia la nota. Es un diseño: no se ejecutó nada contra un sistema real.

