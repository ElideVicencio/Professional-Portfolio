# Documentación REST | API-004

## Crear reservación

`POST /reservations` · Permiso `reservations:create` · Bearer token

Base ilustrativa: `https://api.reserva360.example/v1` (no operativa).

| Campo | Tipo | Requerido | Restricción |
| --- | --- | --- | --- |
| serviceId | UUID | Sí | Servicio habilitado |
| slotId | UUID | Sí | Horario futuro del mismo servicio |
| comments | string | No | Hasta 500 caracteres; null explícito no permitido |

### Solicitud JSON

```json
{
  "serviceId": "550e8400-e29b-41d4-a716-446655440010",
  "slotId": "550e8400-e29b-41d4-a716-446655440011",
  "comments": "Primera reservación del usuario."
}
```

### Respuesta 201 Created

Incluye `Location` y `Cache-Control: no-store`.

```json
{
  "reservationId": "550e8400-e29b-41d4-a716-446655440020",
  "userId": "550e8400-e29b-41d4-a716-446655440001",
  "serviceId": "550e8400-e29b-41d4-a716-446655440010",
  "slotId": "550e8400-e29b-41d4-a716-446655440011",
  "startDateTime": "2027-01-15T16:00:00Z",
  "endDateTime": "2027-01-15T17:00:00Z",
  "timeZone": "America/Mexico_City",
  "status": "CONFIRMED",
  "comments": "Primera reservación del usuario.",
  "createdAt": "2026-12-22T18:30:00Z"
}
```

### Respuestas de error seleccionadas

| HTTP | Código | Condición |
| --- | --- | --- |
| 400 | SLOT_SERVICE_MISMATCH | Horario de otro servicio |
| 401 | UNAUTHORIZED | Autenticación inválida |
| 403 | FORBIDDEN | Permiso insuficiente |
| 409 | SLOT_NOT_AVAILABLE | Horario iniciado o no disponible |
| 409 | RESERVATION_ALREADY_EXISTS | Duplicidad del mismo propietario |

[Descargar muestra OpenAPI 3.0.3](openapi.yaml)

Extracto de API-004 y su contrato OpenAPI. Los ejemplos son ficticios y no deben enviarse a un servicio real.
