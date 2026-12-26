# 01 · Plan de pruebas (registro de usuarios) · versión mejorada

Mejoras pedidas por el Ticher (97 %). Es un documento de diseño sobre un sistema hipotético.

## Trazabilidad

| Requisito | Objetivo | Criterio de aceptación | Casos |
|---|---|---|---|
| RF-01 El usuario se registra con correo y contraseña | Validar el alta | CA-01 | TC-REG-01 |
| RF-02 Se rechazan correos inválidos | Validar entradas | CA-02 | TC-REG-02 |
| RF-03 Se rechazan contraseñas débiles | Validar entradas | CA-03 | TC-REG-03 |
| RF-04 No se permiten correos duplicados | Integridad de datos | CA-04 | TC-REG-04 |

## Caso completo de ejemplo

**TC-REG-01 · Registro exitoso.** Precondición: el correo no existe. Pasos: abrir el formulario, ingresar un correo válido y una contraseña que cumpla la política, enviar. Resultado esperado: se crea la cuenta y se muestra la confirmación. Postcondición: el usuario existe una sola vez. Evidencia: captura y registro de la respuesta.

## Aprobación y evidencia

La aprobación final la formaliza el responsable de QA junto al responsable del producto. La evidencia se guarda en el repositorio de pruebas del proyecto, con el identificador del caso en el nombre del archivo.

## Esfuerzo por actividad

| Actividad | Días |
|---|---|
| Diseño de casos | 2 |
| Preparación del entorno | 1 |
| Ejecución | 3 |
| Reporte de cierre | 1 |

## Plantilla de informe de cierre

Alcance probado, casos ejecutados y resultados, defectos abiertos por severidad, decisión de salida (aprobado, aprobado con riesgos o rechazado) y responsables.

---
Elaborado con ayuda de Claude (IA) y revisado por el estudiante. Esta versión mejorada se hizo después de la entrega y no cambia la nota. Es un diseño: no se ejecutó nada contra un sistema real.

