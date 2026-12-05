# Informe de Verificación del Diseño y Trazabilidad
## Sistema Integral para Gimnasios

### 1. Propósito del informe
Verificar que los entregables de diseño (arquitectura, diagrama de clases, componentes, despliegue y modelo de datos) cumplen el 100 % de los requisitos del informe de análisis (Guía 1) antes de pasar a la fase de codificación.

### 2. Matriz de Trazabilidad del Diseño (Directa e Inversa)
| Requisito | Caso de Uso | Clases / Componentes de Diseño | Tablas (3FN) |
| :--- | :--- | :--- | :--- |
| **RF-01** | CU-01 | `Socio`, Comp. Autenticación/Socios | `socio`, `telefono_socio` |
| **RF-02** | CU-02 | `Membresia`, `MembresiaFacade`, Comp. Membresías | `plan`, `membresia` |
| **RF-03** | CU-03, CU-04 | `Pago`, `IMedioPago`, `IEstrategiaDescuento` | `pago` |
| **RF-04** | CU-05 | Comp. Control de Acceso | `acceso`, `membresia`, `socio` |
| **RF-05** | CU-06 | Comp. Clases y Valoraciones | `clase_grupal`, `reserva`, `entrenador` |
| **RF-06** | CU-07 | Comp. Clases y Valoraciones | `valoracion_fisica`, `entrenador` |
| **RF-07** | CU-08 | `MembresiaFacade` (Notificaciones) | `membresia`, `socio` |

**Trazabilidad inversa:** Todas las clases y tablas diseñadas responden al menos a un requisito del análisis; no se detectaron clases ni tablas huérfanas (sin origen en el SRS).

### 3. Lista de Chequeo de Verificación del Diseño (con severidad)
*Regla de aprobación: ningún criterio de severidad **Crítica** puede quedar incumplido.*

| ID | Criterio verificable (Sí / No) | Severidad | Cumple | Evidencia |
| :--- | :--- | :---: | :---: | :--- |
| **VD-01** | ¿Cada requisito funcional (RF-01 a RF-07) tiene al menos una clase/componente y una tabla asociadas? | Crítica | **Sí** | Matriz de trazabilidad (sección 2). |
| **VD-02** | ¿Todas las tablas del modelo lógico tienen llave primaria definida y respetan 3FN? | Crítica | **Sí** | Script DDL en `01-Modelo-Datos-Normalizacion-y-Seguridad.md`. |
| **VD-03** | ¿Los valores monetarios usan tipo exacto `DECIMAL` en lugar de `FLOAT`? | Crítica | **Sí** | `precio_base` y `monto` definidos como `DECIMAL(12,2)`. |
| **VD-04** | ¿Existen políticas documentadas de seguridad para datos sensibles (Ley 1581) y control por roles? | Crítica | **Sí** | Sección 4 de `01-Modelo-Datos-Normalizacion-y-Seguridad.md`. |
| **VD-05** | ¿La capa de presentación accede a los datos únicamente a través de la lógica de negocio (sin saltarse capas)? | Alta | **Sí** | Diagrama de componentes en G2-P1. |
| **VD-06** | ¿El diagrama de clases incluye visibilidad, tipos de datos, parámetros y reduce acoplamiento con interfaces? | Alta | **Sí** | Uso de `IMedioPago`, `IEstrategiaDescuento` y `MembresiaFacade`. |
| **VD-07** | ¿Los nombres de tablas y columnas siguen un estándar uniforme (`snake_case`)? | Media | **Sí** | Verificado en DDL y diccionario de datos. |

### 4. Registro de hallazgos priorizados y cierre
1. **[Crítico - Cerrado]:** En un borrador inicial, la vista de control de acceso consultaba directamente la tabla `membresia`. Se corrigió enrutando la consulta por el componente de negocio `Comp. Control de Acceso`.
2. **[Crítico - Cerrado]:** El valor del pago usaba tipo flotante. Se corrigió a `DECIMAL(12,2)` para evitar errores de redondeo contable.
3. **[Medio - Cerrado]:** Se verificó que la inspección fue revisada contra los criterios objetivos de la lista de chequeo, dejando el diseño **Aprobado** para pasar a codificación.
