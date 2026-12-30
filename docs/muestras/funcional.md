# Análisis funcional | Creación de reservación

**RF-RES-001 · CU-004 · PRO-004 · API-004**

Actor: usuario autenticado con permiso de creación. Objetivo: confirmar un horario futuro disponible.

## Reglas seleccionadas

| ID | Regla |
| --- | --- |
| RN-RES-002 | Revalidar disponibilidad al crear. |
| RN-RES-003 | Una sola reservación confirmada por horario. |
| RN-RES-007 | El horario corresponde al servicio solicitado. |
| RN-RES-009 | El propietario se obtiene de la autenticación. |
| RN-RES-012 | Evaluar duplicidad propia antes del conflicto general de disponibilidad. |

## Flujo resumido

```mermaid
flowchart TD
 A[Solicitud] --> B[Validar autenticación, permiso y entrada]
 B --> C[Validar servicio y horario]
 C --> D{Horario futuro}
 D -->|No| E[409 No disponible]
 D -->|Sí| F{Duplicidad propia}
 F -->|Sí| G[409 Duplicidad]
 F -->|No| H{Disponible}
 H -->|No| E
 H -->|Sí| I[Revalidar y confirmar atómicamente]
 I -->|Éxito| J[201 Confirmada y evento]
 I -->|Fallo| K[Sin cambios parciales]
```

Diagrama adaptado y simplificado: no representa todas las excepciones del contrato. La reservación, la ocupación y el evento se confirman conjuntamente; un fallo previo a la confirmación revierte los cambios.
