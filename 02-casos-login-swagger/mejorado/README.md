# 02 · Casos de prueba de login · versión mejorada

Mejoras pedidas por el Ticher (89 %): justificar prioridades, agregar postcondiciones y desarrollar los casos límite. La exploración con Insomnia ya se hizo (ver `../../08-insomnia-swagger`).

| ID | Caso | Prioridad y motivo | Esperado | Postcondición |
|---|---|---|---|---|
| TC-LOG-01 | Credenciales válidas | Alta: es el flujo principal | Acceso y sesión iniciada | Sesión activa |
| TC-LOG-02 | Contraseña incorrecta | Alta: es el error más común y de seguridad | Mensaje genérico, sin acceso | Sin sesión, intento registrado |
| TC-LOG-03 | Campos vacíos | Media: validación básica | Mensaje de campos obligatorios | Sin sesión |
| TC-LOG-04 | Correo con formato inválido | Media | Mensaje de formato | Sin sesión |
| TC-LOG-05 | Cuenta inactiva | Alta: riesgo de acceso indebido | Acceso denegado con mensaje claro | Sin sesión |
| TC-LOG-06 | Intentos fallidos múltiples | Alta: ataque por fuerza bruta | Bloqueo temporal tras el límite definido | Cuenta bloqueada o con espera |

## Matriz de cobertura

| Aspecto | Casos |
|---|---|
| Camino feliz | TC-LOG-01 |
| Entradas inválidas | TC-LOG-03, TC-LOG-04 |
| Autorización y estado de la cuenta | TC-LOG-02, TC-LOG-05 |
| Seguridad | TC-LOG-02, TC-LOG-06 |

Criterio observable: cada caso se da por aprobado cuando el mensaje y el estado de la sesión coinciden con lo esperado.

---
Elaborado con ayuda de Claude (IA) y revisado por el estudiante. Esta versión mejorada se hizo después de la entrega y no cambia la nota. Es un diseño: no se ejecutó nada contra un sistema real.

