# Plan de Análisis y Selección de Metodología
## Sistema Integral para Gimnasios

### 1. Caracterización de la solución de software
- **Nombre del proyecto:** Sistema Integral para Gimnasios (SIGym).
- **Objetivo general:** Centralizar la gestión operativa y administrativa de un gimnasio: registro de socios, control de membresías y pagos, control de acceso diario, reserva de clases grupales y seguimiento de rutinas/valoraciones físicas.
- **Tipo de proyecto:** Aplicación web administrativa y portal de socios (sistema de información transaccional).
- **Tamaño del equipo:** Equipo pequeño (1 a 4 desarrolladores en entorno formativo).
- **Estabilidad de los requisitos:** Media-variable. El núcleo del negocio (socios, membresías, pagos) es estable, pero las reglas de promociones, horarios de clases y reportes evolucionan según la retroalimentación del cliente.
- **Disponibilidad del cliente:** Alta; permite revisiones frecuentes por iteración.
- **Restricciones principales:** Plazo acotado por fases formativas, protección de datos personales y de salud básica (Ley 1581 de 2012) y trazabilidad documental de los artefactos de análisis.

### 2. Selección justificada de la metodología
Se compararon tres alternativas principales:

| Criterio | Cascada | RUP | Scrum (Seleccionada) |
| :--- | :--- | :--- | :--- |
| **Manejo de cambios** | Bajo (requisitos congelados) | Medio (por fases e hitos) | Alto (backlog priorizado) |
| **Tamaño de equipo** | Equipos medianos/grandes | Equipos medianos/grandes | Equipos pequeños (3-9) |
| **Entregas de valor** | Una sola entrega final | Al final de cada fase | Incrementos cortos (sprints) |
| **Carga documental** | Muy alta | Alta | Ligera y orientada a valor |

**Decisión:** Se selecciona **Scrum** como marco de trabajo ágil e iterativo, complementado con artefactos esenciales de modelado UML (casos de uso, modelo de dominio y MER) para garantizar la trazabilidad exigida en la fase de análisis.
- **Justificación:** El tamaño reducido del equipo, la necesidad de validar pantallas y flujos con el dueño del gimnasio en ciclos cortos y la evolución esperada de reglas comerciales hacen que un enfoque secuencial (Cascada) resulte rígido y que RUP completo resulte sobredimensionado.

### 3. Plan de actividades de análisis y cronograma
Las actividades de análisis se organizan en iteraciones cortas (sprints de 1 semana) con entregables verificables:

| Iteración | Actividad de análisis | Prioridad | Entregable |
| :--- | :--- | :--- | :--- |
| **Semana 1** | Caracterización de la solución y selección metodológica | Alta | Plan de análisis y metodología |
| **Semana 1** | Refinamiento de requisitos funcionales (RF) y no funcionales (RNF) | Alta | Catálogo de requisitos (SRS base) |
| **Semana 2** | Identificación de actores y modelado de casos de uso | Alta | Diagrama de casos de uso y plantillas extendidas |
| **Semana 2** | Modelado de flujos y estructura conceptual del negocio | Alta | Diagramas de actividades y modelo de dominio |
| **Semana 3** | Modelado conceptual de datos (entidades y cardinalidades) | Alta | Modelo Entidad-Relación (MER) |
| **Semana 3** | Verificación, trazabilidad y validación con prototipo inicial | Media-Alta | Informe de análisis, matriz de trazabilidad y lista de chequeo |

### 4. Requisitos base del sistema
#### Requisitos Funcionales (RF)
- **RF-01:** Gestionar socios (registrar, consultar, actualizar e inactivar socios).
- **RF-02:** Gestionar planes y membresías (asignar plan, renovar, suspender y consultar vigencia).
- **RF-03:** Registrar pagos de membresías y emitir comprobante.
- **RF-04:** Controlar el ingreso diario de socios validando membresía activa.
- **RF-05:** Gestionar clases grupales y reservas con control de cupo máximo.
- **RF-06:** Registrar valoraciones físicas y rutinas asignadas por el entrenador.
- **RF-07:** Enviar recordatorios automáticos de vencimiento de membresía.

#### Requisitos No Funcionales (RNF)
- **RNF-01 (Rendimiento):** Toda consulta de vigencia o control de acceso debe responder en menos de 2 segundos.
- **RNF-02 (Seguridad):** Acceso mediante autenticación con roles diferenciados (Administrador, Recepcionista, Entrenador, Socio) y protección de datos sensibles de salud.
- **RNF-03 (Disponibilidad):** Disponibilidad mínima del 99 % en horario operativo del gimnasio.
- **RNF-04 (Usabilidad):** Interfaz responsiva para escritorio (recepción) y móvil (socios).
