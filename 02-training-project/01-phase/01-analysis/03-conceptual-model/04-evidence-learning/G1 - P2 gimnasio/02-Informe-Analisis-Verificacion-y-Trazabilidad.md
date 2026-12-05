# Informe de Análisis, Verificación y Trazabilidad
## Sistema Integral para Gimnasios

### 1. Resumen ejecutivo del análisis
El presente informe consolida la especificación del modelo conceptual del **Sistema Integral para Gimnasios (SIGym)**. Se definieron 7 requisitos funcionales (RF-01 a RF-07) y 4 no funcionales (RNF-01 a RNF-04), cubiertos mediante 8 casos de uso, 2 diagramas de actividades clave, un Modelo de Dominio de 9 clases conceptuales y un Modelo Entidad-Relación (MER) de 10 entidades.

### 2. Matriz de Trazabilidad (Análisis)
| Requisito | Caso de Uso | Clases del Dominio | Entidades del MER |
| :--- | :--- | :--- | :--- |
| **RF-01** Gestionar socios | CU-01 | Socio | SOCIO, TELEFONO_SOCIO |
| **RF-02** Gestionar planes y membresías | CU-02 | Plan, Membresia, Socio | PLAN, MEMBRESIA, SOCIO |
| **RF-03** Registrar pagos | CU-03, CU-04 | Pago, Membresia | PAGO, MEMBRESIA |
| **RF-04** Controlar ingreso diario | CU-05 | Acceso, Socio, Membresia | ACCESO, SOCIO, MEMBRESIA |
| **RF-05** Clases grupales y reservas | CU-06 | ClaseGrupal, Reserva, Socio, Entrenador | CLASE_GRUPAL, RESERVA, SOCIO, ENTRENADOR |
| **RF-06** Valoraciones físicas y rutinas | CU-07 | ValoracionFisica, Socio, Entrenador | VALORACION_FISICA, SOCIO, ENTRENADOR |
| **RF-07** Recordatorios de vencimiento | CU-08 | Membresia, Socio | MEMBRESIA, SOCIO |

### 3. Lista de Chequeo de Verificación del Análisis
| ID | Criterio verificable (Sí / No) | Cumple | Evidencia / Observación |
| :--- | :--- | :---: | :--- |
| **C-01** | ¿La metodología seleccionada está justificada frente a otras alternativas según las características del proyecto? | **Sí** | Tabla comparativa en `01-Plan-de-Analisis-y-Metodologia.md`. |
| **C-02** | ¿El 100 % de los requisitos funcionales (RF-01 a RF-07) tiene al menos un caso de uso asociado? | **Sí** | Verificado en la Matriz de Trazabilidad (sección 2). |
| **C-03** | ¿Todos los actores quedan fuera de la frontera del sistema y los casos de uso usan verbo + objeto? | **Sí** | Diagrama de Casos de Uso en G1-P1. |
| **C-04** | ¿Las plantillas extendidas omiten detalles tecnológicos (SQL, motores, lenguajes)? | **Sí** | Redactadas en intención de usuario y respuesta del sistema. |
| **C-05** | ¿Cada nodo de decisión en los diagramas de actividades tiene todas sus salidas rotuladas y documentadas en la plantilla? | **Sí** | Salidas `[Sí]` / `[No]` coinciden con FA-01 y FA-02. |
| **C-06** | ¿El atributo multivalor *teléfono* del socio fue modelado como entidad separada en el MER? | **Sí** | Entidad `TELEFONO_SOCIO` ligada 1:N a `SOCIO`. |
| **C-07** | ¿El modelo de dominio carece de métodos técnicos, visibilidad o tipos de motor? | **Sí** | Solo conceptos del negocio, atributos y multiplicidades. |

### 4. Registro de hallazgos y correcciones aplicadas
- **Hallazgo 1 (Corregido):** Inicialmente el teléfono del socio figuraba como un solo campo de texto. Se corrigió creando `TELEFONO_SOCIO` (1:N) en el MER para respetar atomicidad.
- **Hallazgo 2 (Corregido):** El envío automático de recordatorios (RF-07) no tenía iniciador en el diagrama de casos de uso. Se incorporó el actor secundario `Reloj del Sistema`.

### 5. Prototipo inicial (Mockup estructural · Pantalla de Control de Acceso - CU-05)
```text
+-------------------------------------------------------------------+
|  SIGym · Control de Acceso                     [Recepcionista ▼]  |
+-------------------------------------------------------------------+
|  Documento del socio: [ 1020304050         ]   [ Validar Ingreso ]|
+-------------------------------------------------------------------+
|  RESULTADO:  [ ✔ ACCESO PERMITIDO ]                               |
|  Socio:      Carlos Andrés Pérez                                  |
|  Plan:       Mensual Full (Vence: 2026-12-20 · 15 días restantes) |
|  Último ingreso: 2026-12-04 07:15 a. m.                           |
+-------------------------------------------------------------------+
|  Acciones rápidas: [ Ver Membresía ]   [ Registrar Pago ]         |
+-------------------------------------------------------------------+
```
*(Validado contra CU-05 y RNF-01: respuesta visual inmediata en una sola consulta).*
