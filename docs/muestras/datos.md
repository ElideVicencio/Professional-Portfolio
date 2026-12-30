# Modelo lógico de datos

Cinco entidades del caso de estudio, sin imponer un diseño físico de base de datos.

| Entidad | Atributos seleccionados |
| --- | --- |
| USER | userId, email, passwordHash, status |
| SERVICE | serviceId, timeZone, isEnabled |
| SLOT | slotId, serviceId, startDateTime, endDateTime |
| RESERVATION | reservationId, userId, slotId, status, comments |
| NOTIFICATION | notificationId, reservationId, type, message, createdAt |

```mermaid
erDiagram
 USER ||--o{ RESERVATION : posee
 SERVICE ||--o{ SLOT : ofrece
 SLOT ||--o{ RESERVATION : historial
 RESERVATION ||--o{ NOTIFICATION : genera
```

Un horario puede tener historial de reservaciones, pero como máximo una confirmada. Los atributos mostrados son una selección; el diagrama representa relaciones lógicas, no tablas físicas ni políticas de retención.
