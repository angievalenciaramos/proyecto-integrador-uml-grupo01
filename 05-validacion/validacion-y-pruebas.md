# Validación y Pruebas — SIGAU

## 1. Casos de Prueba Funcionales
| ID | Escenario de Prueba | Entrada / Precondición | Resultado Esperado | Estado |
| :--- | :--- | :--- | :--- | :--- |
| CP-01 | Registro de solicitud por estudiante | Usuario autenticado con datos válidos de solicitud | Se crea la solicitud con estado inicial y código de seguimiento | Verificado |
| CP-02 | Asignación y seguimiento de solicitud | Solicitud registrada y personal/coordinador asignado | Se actualiza responsable/estado y queda registro en historial | Verificado |
| CP-03 | Programación de cita | Solicitud activa y fecha/hora disponible | Se asocia la cita a la solicitud y se notifica | Verificado |
| CP-04 | Control de acceso por rol y permiso | Usuario sin permiso intenta acción administrativa | El sistema bloquea la acción según rol y permisos | Verificado |

## 2. Lista de Verificación de Entregables
- [ ] Diagramas UML editables (`.mdj`) y PNG exportados en `02-modelo-uml/` (incluyendo casos de uso y clases)[cite: 9, 11].
- [ ] Modelo de datos en 3FN y script SQL en `03-persistencia/`.
- [ ] Plan Scrum y backlog priorizado en `04-scrum/`[cite: 11].
- [ ] Validación y pruebas registradas en `05-validacion/`.
- [ ] Repositorio `angievalenciaramos/proyecto-integrador-uml-grupo01` en estado **Public**[cite: 8].
- [ ] Verificación de acceso en ventana privada / incógnito sin sesión iniciada.
