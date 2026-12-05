# Diagramas de Actividades, Modelo de Dominio y MER
## Sistema Integral para Gimnasios

### 1. Diagrama de Actividades · CU-02/CU-03: Registrar y pagar membresía
```mermaid
flowchart TD
    Inicio((Inicio)) --> A[Seleccionar socio y plan]
    A --> B[Calcular fechas y valor total]
    B --> C{¿Tiene cupón vigente?}
    C -->|Sí| D[Validar y aplicar descuento]
    C -->|No| E[Mantener valor original]
    D --> F[Seleccionar medio de pago]
    E --> F
    F --> G{¿Pago electrónico?}
    G -->|Sí| H[Solicitar autorización a Pasarela]
    G -->|No| J[Registrar pago en efectivo]
    H --> I{¿Pago aprobado?}
    I -->|Sí| K[Registrar pago y activar membresía]
    I -->|No| L[Notificar rechazo y permitir reintento]
    L --> FinErr((Fin))
    J --> K
    K --> M[Emitir comprobante]
    M --> Fin((Fin))
```

### 2. Diagrama de Actividades · CU-05: Controlar acceso de socio
```mermaid
flowchart TD
    Inicio((Inicio)) --> A[Ingresar documento del socio]
    A --> B{¿Socio existe?}
    B -->|No| C[Mostrar alerta: socio no registrado]
    C --> Fin1((Fin))
    B -->|Sí| D{¿Membresía vigente?}
    D -->|No| E[Registrar intento denegado y mostrar alerta]
    E --> Fin2((Fin))
    D -->|Sí| F[Registrar ingreso permitido]
    F --> Fin3((Fin))
```

### 3. Modelo de Dominio (Clases conceptuales del negocio)
*(Sin tipos de datos de motor, sin métodos de diseño ni detalles de interfaz)*

```mermaid
classDiagram
    class Socio {
        documento
        nombreCompleto
        correo
        fechaNacimiento
        estado
    }
    class Plan {
        nombre
        duracionDias
        precioBase
    }
    class Membresia {
        fechaInicio
        fechaFin
        estado
    }
    class Pago {
        fechaPago
        monto
        medioPago
        referencia
    }
    class Acceso {
        fechaHora
        resultado
    }
    class ClaseGrupal {
        nombre
        horario
        cupoMaximo
    }
    class Reserva {
        fechaReserva
        estado
    }
    class Entrenador {
        documento
        nombreCompleto
        especialidad
    }
    class ValoracionFisica {
        fecha
        peso
        estatura
        observaciones
    }

    Socio "1" --> "0..*" Membresia : adquiere
    Plan "1" --> "0..*" Membresia : define
    Membresia "1" --> "1..*" Pago : se cubre con
    Socio "1" --> "0..*" Acceso : registra
    Socio "1" --> "0..*" Reserva : realiza
    ClaseGrupal "1" --> "0..*" Reserva : tiene
    Entrenador "1" --> "0..*" ClaseGrupal : dirige
    Socio "1" --> "0..*" ValoracionFisica : recibe
    Entrenador "1" --> "0..*" ValoracionFisica : realiza
```

### 4. Modelo Entidad-Relación (MER) Conceptual
```mermaid
erDiagram
    SOCIO ||--o{ TELEFONO_SOCIO : posee
    SOCIO ||--o{ MEMBRESIA : contrata
    PLAN ||--o{ MEMBRESIA : clasifica
    MEMBRESIA ||--|{ PAGO : genera
    SOCIO ||--o{ ACCESO : registra
    SOCIO ||--o{ RESERVA : solicita
    CLASE_GRUPAL ||--o{ RESERVA : ocupa
    ENTRENADOR ||--o{ CLASE_GRUPAL : dicta
    SOCIO ||--o{ VALORACION_FISICA : tiene
    ENTRENADOR ||--o{ VALORACION_FISICA : evalua

    SOCIO {
        string documento PK
        string nombre_completo
        string correo
        string estado
    }
    TELEFONO_SOCIO {
        int id_telefono PK
        string numero
    }
    PLAN {
        int id_plan PK
        string nombre
        int duracion_dias
        decimal precio_base
    }
    MEMBRESIA {
        int id_membresia PK
        date fecha_inicio
        date fecha_fin
        string estado
    }
    PAGO {
        int id_pago PK
        datetime fecha_pago
        decimal monto
        string medio_pago
    }
    ACCESO {
        int id_acceso PK
        datetime fecha_hora
        string resultado
    }
    CLASE_GRUPAL {
        int id_clase PK
        string nombre
        datetime fecha_hora
        int cupo_maximo
    }
    RESERVA {
        int id_reserva PK
        datetime fecha_reserva
        string estado
    }
    ENTRENADOR {
        string documento PK
        string nombre_completo
        string especialidad
    }
    VALORACION_FISICA {
        int id_valoracion PK
        date fecha
        decimal peso
        decimal estatura
    }
```
