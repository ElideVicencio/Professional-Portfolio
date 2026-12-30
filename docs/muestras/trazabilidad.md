# Trazabilidad y diseño de pruebas

## De requisito a prueba

| Artefacto | Identificador |
| --- | --- |
| Requisito funcional | RF-RES-001 |
| Caso de uso | CU-004 |
| Operación REST | API-004 |
| Historia | HU-RES-001 |
| Criterio de aceptación | CA-01 de HU-RES-001 |
| Caso de prueba | CT-004-01 |
| Referencia funcional | CP-RES-001 (cobertura parcial según catálogo) |

## Criterio de aceptación (adaptación)

```gherkin
Característica: Creación de reservación
  Escenario: CA-01 - Flujo principal
    Dado un usuario activo con token válido y permiso de creación
    Y un servicio habilitado con horario futuro libre del mismo servicio
    Cuando solicita crear una reservación con datos válidos
    Entonces recibe HTTP 201 y una representación CONFIRMED
    Y se confirman conjuntamente reservación, ocupación y evento
```

## CT-004-01 | Diseño de prueba

| Elemento | Diseño |
| --- | --- |
| Preparación | Usuario activo autorizado; horario futuro libre; sin duplicidad |
| Acción | POST /reservations con servicio y horario válidos |
| Resultado esperado | HTTP 201, Location, estado CONFIRMED y evento RESERVATION_CREATED |
| Evidencia prevista | Solicitud y respuesta sanitizadas; comparación de estado antes y después |
| Estado | No ejecutado |

La trazabilidad permite evaluar el impacto de cambios y relacionar criterios con resultados observables. No implica certificación exhaustiva ni ejecución de pruebas.
