# Artefactos de Diseño y Arquitectura
## Sistema Integral para Gimnasios

### 1. Decisión arquitectónica
- **Estilo seleccionado:** **Monolito modular en 3 capas** (Presentación, Lógica de Negocio, Acceso a Datos) aplicando el patrón **MVC** en la capa web y exponiendo servicios **REST** sobre HTTP para el portal móvil de socios.
- **Justificación:** Para un equipo pequeño (1–4 personas) y una carga operativa moderada de un gimnasio, un monolito modular en capas ofrece bajo costo operativo, alta cohesión por módulo y mantenimiento sencillo, evitando la sobrecarga innecesaria de microservicios.
- **Atributos de calidad (RNF):**
  - *Rendimiento (RNF-01 < 2 s):* Consultas indexadas por documento en `acceso` y `membresia`.
  - *Disponibilidad (RNF-03 99 %):* Despliegue con instancias redundantes detrás de un balanceador de carga y respaldos automáticos.

### 2. Patrones de diseño GoF aplicados
1. **Estrategia (`IEstrategiaDescuento`):** Permite intercambiar reglas de descuento (estudiante, temporada, cupón) sin cadenas de `if-else` en `MembresiaService`.
2. **Fachada (`MembresiaFacade`):** Coordina en una sola operación (`registrarMembresia()`) a `SocioService`, `PagoService` y `NotificacionService`, evitando acoplamiento desde los controladores.
3. **Polimorfismo / Inversión de dependencias (`IMedioPago`):** `PagoService` depende de la interfaz `IMedioPago` (`PagoEfectivo`, `PagoPasarela`), permitiendo agregar nuevos medios (ej. PSE) sin modificar la lógica existente.

### 3. Diagrama de Clases de Diseño (UML)
```mermaid
classDiagram
    class Socio {
        -int idSocio
        -String documento
        -String nombreCompleto
        -String correo
        -String estado
        +estaActivo() boolean
    }
    class Membresia {
        -int idMembresia
        -LocalDate fechaInicio
        -LocalDate fechaFin
        -String estado
        +estaVigente(LocalDate fecha) boolean
    }
    class Pago {
        -int idPago
        -LocalDateTime fechaPago
        -BigDecimal monto
        -String referencia
    }
    class IEstrategiaDescuento {
        <<interface>>
        +aplicar(BigDecimal valorBase) BigDecimal
    }
    class DescuentoCupon {
        -BigDecimal porcentaje
        +aplicar(BigDecimal valorBase) BigDecimal
    }
    class IMedioPago {
        <<interface>>
        +procesar(BigDecimal monto) boolean
    }
    class PagoEfectivo {
        +procesar(BigDecimal monto) boolean
    }
    class PagoPasarela {
        +procesar(BigDecimal monto) boolean
    }
    class MembresiaFacade {
        -IMedioPago medioPago
        -IEstrategiaDescuento descuento
        +registrarMembresia(int idSocio, int idPlan) Pago
    }

    Socio "1" --> "0..*" Membresia
    Membresia "1" --> "1..*" Pago
    IEstrategiaDescuento <|.. DescuentoCupon
    IMedioPago <|.. PagoEfectivo
    IMedioPago <|.. PagoPasarela
    MembresiaFacade --> IMedioPago
    MembresiaFacade --> IEstrategiaDescuento
    MembresiaFacade --> Membresia
```

### 4. Diagrama de Componentes
```mermaid
flowchart LR
    subgraph Presentacion["Capa de Presentación"]
        Web[Portal Web / Recepción]
        Movil[App Web Móvil Socios]
    end
    subgraph Negocio["Capa de Lógica de Negocio"]
        Auth[Comp. Autenticación]
        Mem[Comp. Membresías y Pagos]
        Acc[Comp. Control de Acceso]
        Cls[Comp. Clases y Valoraciones]
    end
    subgraph Datos["Capa de Acceso a Datos"]
        Repo[Repositorios / ORM]
    end
    Ext[(Pasarela de Pagos Externa)]

    Web --> Auth
    Web --> Mem
    Web --> Acc
    Movil --> Auth
    Movil --> Cls
    Mem --> Repo
    Acc --> Repo
    Cls --> Repo
    Mem -.->|REST HTTPS| Ext
```

### 5. Diagrama de Despliegue
```mermaid
flowchart TB
    Cli["Navegador Cliente (Recepción / Socio)"] -->|HTTPS| LB["Nodo Balanceador (Nginx)"]
    LB --> App1["Nodo Aplicación 1 (Contenedor Backend + API)"]
    LB --> App2["Nodo Aplicación 2 (Contenedor Backend + API)"]
    App1 -->|TLS / SQL| DB1[("Nodo BD Principal (PostgreSQL)")]
    App2 -->|TLS / SQL| DB1
    DB1 -.->|Replicación| DB2[("Nodo BD Réplica + Respaldos")]
```
