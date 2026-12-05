# Propuesta Técnica y Económica
## Sistema Integral para Gimnasios (SIGym)

### 1. Presentación y objetivo
Presentamos la propuesta técnico-económica para el diseño, desarrollo, despliegue y puesta en marcha del **Sistema Integral para Gimnasios (SIGym)**, una solución web responsiva orientada a optimizar el control de socios, membresías, pagos, acceso diario, clases grupales y valoraciones físicas.

### 2. Alcance de la solución
**Incluye:**
1. Módulo de gestión de socios y control de acceso por documento/QR (RF-01, RF-04).
2. Módulo de planes, membresías, descuentos y pagos con integración a pasarela (RF-02, RF-03).
3. Módulo de reserva de clases grupales con control de cupos y cruces de horario (RF-05).
4. Módulo de valoraciones físicas y rutinas con cifrado de datos sensibles (RF-06).
5. Notificaciones automáticas de vencimiento de membresía (RF-07).
6. Manual de usuario, manual técnico y capacitación al personal del gimnasio (4 horas).

**No incluye (fuera de alcance en esta versión):**
- Adquisición física de torniquetes biométricos (el sistema queda listo para integrarse en fase futura).
- Facturación electrónica DIAN directa (se emite comprobante interno de pago).

### 3. Cronograma de ejecución (12 semanas · Metodología Scrum)
| Fase / Sprint | Duración | Entregables principales |
| :--- | :---: | :--- |
| **Sprint 1–2** | Semanas 1–4 | Configuración de entorno, base de datos 3FN, autenticación por roles y gestión de socios. |
| **Sprint 3–4** | Semanas 5–8 | Planes, membresías, pagos (pasarela), descuentos y control de acceso en recepción. |
| **Sprint 5** | Semanas 9–10 | Clases grupales, reservas, valoraciones físicas y recordatorios automáticos. |
| **Sprint 6** | Semanas 11–12 | Pruebas integrales, despliegue en nube, capacitación y acta de entrega final. |

### 4. Propuesta Económica (Presupuesto en COP)
| Ítem | Concepto | Cantidad / Unidad | Valor Unitario (COP) | Subtotal (COP) |
| :---: | :--- | :---: | ---: | ---: |
| 1 | Análisis, diseño de arquitectura y base de datos | 1 global | $1.800.000 | $1.800.000 |
| 2 | Desarrollo de software (Backend, Frontend Web y API) | 240 horas | $35.000 | $8.400.000 |
| 3 | Pruebas de calidad, seguridad y despliegue en nube | 40 horas | $35.000 | $1.400.000 |
| 4 | Capacitación a usuarios y documentación (manuales) | 1 global | $600.000 | $600.000 |
| 5 | Infraestructura nube + dominio + SSL (primer año) | 12 meses | $320.000 | $3.840.000 |
| | **TOTAL INVERSIÓN (Primer año llave en mano)** | | | **$16.040.000** |

*Nota: A partir del segundo año, el cliente solo asume la renovación de infraestructura nube/dominio ($3.840.000 COP/año) y soporte opcional.*

### 5. Condiciones comerciales, garantía y soporte (SLA)
- **Forma de pago:** 30 % al firmar el acta de inicio, 40 % al aprobar el Sprint 4 (módulo de pagos y acceso) y 30 % contra entrega final y capacitación.
- **Validez de la oferta:** 30 días calendario a partir de la fecha de emisión.
- **Garantía:** 90 días calendario sobre defectos de funcionamiento del software entregado, sin costo adicional.
- **Soporte (SLA durante garantía):** Atención de incidentes críticos (caída del servicio) en menos de 4 horas hábiles; incidentes menores en menos de 24 horas hábiles.

### 6. Lista de Chequeo de Validación de la Propuesta Técnica
| ID | Criterio verificable (Sí / No) | Cumple | Evidencia |
| :--- | :--- | :---: | :--- |
| **PT-01** | ¿La propuesta delimita claramente lo que incluye y lo que queda fuera de alcance? | **Sí** | Sección 2 de este documento. |
| **PT-02** | ¿Existe trazabilidad entre el alcance presupuestado y los requisitos (RF-01 a RF-07)? | **Sí** | Cada módulo referencia sus RF. |
| **PT-03** | ¿La selección de infraestructura está respaldada por una comparativa de proveedores? | **Sí** | Matriz ponderada en G3-P1. |
| **PT-04** | ¿El presupuesto discrimina desarrollo, infraestructura y capacitación con valores claros? | **Sí** | Tabla de sección 4. |
| **PT-05** | ¿Se incluyen cronograma, forma de pago, validez de oferta y garantía/SLA? | **Sí** | Secciones 3 y 5. |
