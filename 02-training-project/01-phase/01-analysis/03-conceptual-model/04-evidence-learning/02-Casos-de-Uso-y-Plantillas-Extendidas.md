# Casos de Uso y Plantillas Extendidas
## Sistema Integral para Gimnasios

### 1. Identificación de actores
| Actor | Tipo | Descripción |
| :--- | :--- | :--- |
| **Recepcionista** | Primario | Registra socios, asigna membresías, cobra pagos y valida ingresos en recepción. |
| **Administrador** | Primario (especializa a Recepcionista) | Puede hacer todo lo del Recepcionista y además gestionar planes, tarifas y reportes. |
| **Entrenador** | Primario | Registra valoraciones físicas, asigna rutinas y gestiona asistencia a clases grupales. |
| **Socio** | Primario | Consulta su membresía, reserva clases grupales y visualiza su rutina. |
| **Pasarela de Pagos** | Secundario | Sistema externo que valida y autoriza pagos electrónicos. |
| **Reloj del Sistema** | Secundario (tiempo) | Dispara diariamente el envío automático de recordatorios de vencimiento. |

### 2. Diagrama de Casos de Uso (UML)
```mermaid
flowchart LR
    Rec([Recepcionista])
    Adm([Administrador])
    Ent([Entrenador])
    Soc([Socio])
    Pas([Pasarela de Pagos])
    Rel([Reloj del Sistema])

    Adm -.->|Generalización| Rec

    subgraph Sistema["Sistema Integral para Gimnasios"]
        CU1(CU-01: Gestionar socios)
        CU2(CU-02: Registrar membresía)
        CU3(CU-03: Pagar membresía)
        CU4(CU-04: Aplicar cupón de descuento)
        CU5(CU-05: Controlar acceso de socio)
        CU6(CU-06: Reservar clase grupal)
        CU7(CU-07: Registrar valoración y rutina)
        CU8(CU-08: Enviar recordatorio de vencimiento)
    end

    Rec --> CU1
    Rec --> CU2
    Rec --> CU5
    CU2 -.->|«include»| CU3
    CU4 -.->|«extend»| CU3
    CU3 --> Pas
    Soc --> CU6
    Ent --> CU7
    Rel --> CU8
```

### 3. Plantillas extendidas de casos de uso

#### CU-02 / CU-03: Registrar y pagar membresía
- **ID:** CU-02 / CU-03
- **Requisitos asociados:** RF-02, RF-03
- **Actor primario:** Recepcionista
- **Actor secundario:** Pasarela de Pagos
- **Precondiciones:** El recepcionista está autenticado en el sistema y el socio existe en estado activo.
- **Flujo principal:**
  1. El recepcionista selecciona al socio y elige el plan de membresía deseado.
  2. El sistema calcula la fecha de inicio, fecha de vencimiento y valor total según la tarifa vigente.
  3. El recepcionista selecciona el medio de pago (efectivo o electrónico) y confirma el cobro.
  4. Si el pago es electrónico, el sistema solicita autorización a la Pasarela de Pagos y recibe confirmación aprobada.
  5. El sistema registra el pago, activa la membresía y genera el comprobante.
- **Flujos alternos:**
  - **FA-01 (Aplicar cupón de descuento - «extend»):** En el paso 2, si el socio presenta un cupón vigente, el sistema valida el código y descuenta el porcentaje correspondiente del valor total.
  - **FA-02 (Pago rechazado):** En el paso 4, si la Pasarela de Pagos rechaza la transacción, el sistema informa el motivo, no activa la membresía y permite elegir otro medio de pago o cancelar.
- **Postcondiciones:** La membresía queda en estado *Activa*, el pago queda registrado y el comprobante queda disponible.

#### CU-05: Controlar acceso de socio
- **ID:** CU-05
- **Requisitos asociados:** RF-04, RNF-01
- **Actor primario:** Recepcionista
- **Precondiciones:** El recepcionista tiene abierta la sesión de control de acceso.
- **Flujo principal:**
  1. El socio presenta su número de documento en recepción.
  2. El recepcionista ingresa o escanea el documento en el sistema.
  3. El sistema verifica que el socio exista y cuente con una membresía vigente a la fecha actual.
  4. El sistema registra la fecha y hora de ingreso y muestra confirmación de acceso permitido.
- **Flujos alternos:**
  - **FA-01 (Membresía vencida o inexistente):** En el paso 3, si la membresía está vencida o suspendida, el sistema muestra alerta de acceso denegado e indica los días de vencimiento para ofrecer renovación.
  - **FA-02 (Socio no encontrado):** En el paso 3, si el documento no existe, el sistema informa el error y ofrece acceso rápido a `CU-01: Gestionar socios`.
- **Postcondiciones:** Queda registrado el evento de ingreso (permitido o denegado) en el historial de accesos.

#### CU-06: Reservar clase grupal
- **ID:** CU-06
- **Requisitos asociados:** RF-05
- **Actor primario:** Socio
- **Precondiciones:** El socio está autenticado y tiene una membresía activa.
- **Flujo principal:**
  1. El socio consulta el calendario de clases grupales disponibles.
  2. El socio selecciona una clase y solicita reservar cupo.
  3. El sistema valida que existan cupos disponibles y que el socio no tenga otra reserva en el mismo horario.
  4. El sistema confirma la reserva y descuenta un cupo disponible de la clase.
- **Flujos alternos:**
  - **FA-01 (Cupo agotado):** En el paso 3, si la clase alcanzó su cupo máximo, el sistema informa que no hay disponibilidad y sugiere horarios alternativos.
  - **FA-02 (Cruce de horario):** En el paso 3, si el socio ya tiene una reserva a la misma hora, el sistema impide la reserva y muestra el conflicto.
- **Postcondiciones:** La reserva queda registrada en estado *Confirmada* y el cupo disponible se actualiza.
