# Modelo de Datos, Normalización (3FN), Diccionario y Seguridad
## Sistema Integral para Gimnasios

### 1. Normalización aplicada (1FN → 2FN → 3FN)
- **1FN:** Todas las columnas son atómicas y sin grupos repetidos (los teléfonos del socio se separan en `telefono_socio`).
- **2FN:** En tablas con relación N:M (`reserva` entre `socio` y `clase_grupal`), no existen dependencias parciales: los atributos propios de la clase permanecen en `clase_grupal` y los del socio en `socio`.
- **3FN:** No existen dependencias transitivas: los datos del plan (`nombre`, `precio_base`) están en `plan` y `membresia` solo referencia `id_plan`; los datos del entrenador están en `entrenador`.
- **Estándar de nombrado:** `snake_case`, nombres descriptivos en singular para tablas y columnas.

### 2. Script SQL del Modelo Lógico/Físico (PostgreSQL)
```sql
CREATE TABLE socio (
    id_socio        SERIAL PRIMARY KEY,
    documento       VARCHAR(20) NOT NULL UNIQUE,
    nombre_completo VARCHAR(120) NOT NULL,
    correo          VARCHAR(120) NOT NULL UNIQUE,
    estado          VARCHAR(20) NOT NULL CHECK (estado IN ('ACTIVO', 'INACTIVO'))
);

CREATE TABLE telefono_socio (
    id_telefono SERIAL PRIMARY KEY,
    id_socio    INT NOT NULL REFERENCES socio(id_socio) ON DELETE CASCADE,
    numero      VARCHAR(20) NOT NULL
);

CREATE TABLE plan (
    id_plan       SERIAL PRIMARY KEY,
    nombre        VARCHAR(80) NOT NULL UNIQUE,
    duracion_dias INT NOT NULL CHECK (duracion_dias > 0),
    precio_base   DECIMAL(12,2) NOT NULL CHECK (precio_base >= 0)
);

CREATE TABLE membresia (
    id_membresia SERIAL PRIMARY KEY,
    id_socio     INT NOT NULL REFERENCES socio(id_socio),
    id_plan      INT NOT NULL REFERENCES plan(id_plan),
    fecha_inicio DATE NOT NULL,
    fecha_fin    DATE NOT NULL,
    estado       VARCHAR(20) NOT NULL CHECK (estado IN ('ACTIVA', 'VENCIDA', 'SUSPENDIDA'))
);

CREATE TABLE pago (
    id_pago      SERIAL PRIMARY KEY,
    id_membresia INT NOT NULL REFERENCES membresia(id_membresia),
    fecha_pago   TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    monto        DECIMAL(12,2) NOT NULL CHECK (monto > 0),
    medio_pago   VARCHAR(30) NOT NULL,
    referencia   VARCHAR(80)
);

CREATE TABLE acceso (
    id_acceso  SERIAL PRIMARY KEY,
    id_socio   INT NOT NULL REFERENCES socio(id_socio),
    fecha_hora TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    resultado  VARCHAR(20) NOT NULL CHECK (resultado IN ('PERMITIDO', 'DENEGADO'))
);

CREATE TABLE entrenador (
    id_entrenador   SERIAL PRIMARY KEY,
    documento       VARCHAR(20) NOT NULL UNIQUE,
    nombre_completo VARCHAR(120) NOT NULL,
    especialidad    VARCHAR(80) NOT NULL
);

CREATE TABLE clase_grupal (
    id_clase      SERIAL PRIMARY KEY,
    id_entrenador INT NOT NULL REFERENCES entrenador(id_entrenador),
    nombre        VARCHAR(80) NOT NULL,
    fecha_hora    TIMESTAMP NOT NULL,
    cupo_maximo   INT NOT NULL CHECK (cupo_maximo > 0)
);

CREATE TABLE reserva (
    id_reserva    SERIAL PRIMARY KEY,
    id_socio      INT NOT NULL REFERENCES socio(id_socio),
    id_clase      INT NOT NULL REFERENCES clase_grupal(id_clase),
    fecha_reserva TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    estado        VARCHAR(20) NOT NULL CHECK (estado IN ('CONFIRMADA', 'CANCELADA')),
    UNIQUE (id_socio, id_clase)
);

CREATE TABLE valoracion_fisica (
    id_valoracion SERIAL PRIMARY KEY,
    id_socio      INT NOT NULL REFERENCES socio(id_socio),
    id_entrenador INT NOT NULL REFERENCES entrenador(id_entrenador),
    fecha         DATE NOT NULL,
    peso_kg       DECIMAL(5,2) NOT NULL CHECK (peso_kg > 0),
    estatura_m    DECIMAL(4,2) NOT NULL CHECK (estatura_m > 0),
    observaciones TEXT
);
```

### 3. Diccionario de Datos (Extracto principal)
| Tabla | Columna | Tipo | Restricciones | Dominio / Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `socio` | `documento` | `VARCHAR(20)` | `NOT NULL`, `UNIQUE` | Identificación única y estable del socio |
| `plan` | `precio_base` | `DECIMAL(12,2)` | `NOT NULL`, `>= 0` | Valor monetario exacto sin error de redondeo |
| `membresia` | `estado` | `VARCHAR(20)` | `NOT NULL`, `CHECK` | Valores: `ACTIVA`, `VENCIDA`, `SUSPENDIDA` |
| `pago` | `monto` | `DECIMAL(12,2)` | `NOT NULL`, `> 0` | Monto pagado en pesos colombianos |
| `acceso` | `resultado` | `VARCHAR(20)` | `NOT NULL`, `CHECK` | Valores: `PERMITIDO`, `DENEGADO` |
| `reserva` | `(id_socio, id_clase)` | Compuesta | `UNIQUE` | Impide doble reserva del mismo socio en una clase |
| `valoracion_fisica` | `observaciones` | `TEXT` | Opcional | Dato sensible de salud (cifrado en reposo) |

### 4. Políticas de Seguridad, Privacidad y Disponibilidad
- **Tratamiento de datos personales y sensibles (Ley 1581 de 2012):**
  - Las valoraciones físicas (`peso_kg`, `estatura_m`, `observaciones`) son **datos sensibles de salud**: requieren autorización previa y expresa, finalidad documentada, cifrado reversible (AES-256) en reposo y transmisión sobre TLS/HTTPS.
  - En caso de socios menores de edad, se exige autorización previa de su representante legal y recolección mínima de datos.
- **Control de acceso por roles (Principio de privilegio mínimo):**
  - `rol_admin`: Gestión total de planes, usuarios y reportes.
  - `rol_recepcion`: Lectura/escritura en `socio`, `membresia`, `pago` y `acceso`; sin acceso a `valoracion_fisica`.
  - `rol_entrenador`: Lectura de `socio`, gestión de `clase_grupal` y `valoracion_fisica`; sin acceso a `pago`.
  - `rol_socio`: Solo lectura de sus propios datos y gestión de sus `reserva`.
- **Disponibilidad y recuperación:** Réplica de base de datos en nodo secundario con conmutación automática + respaldos diarios programados fuera del nodo principal con pruebas periódicas de restauración.
