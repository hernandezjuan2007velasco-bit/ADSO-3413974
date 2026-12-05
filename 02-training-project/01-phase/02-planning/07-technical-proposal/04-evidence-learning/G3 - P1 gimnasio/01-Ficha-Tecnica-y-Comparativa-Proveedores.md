# Ficha Técnica y Comparativa de Proveedores
## Sistema Integral para Gimnasios (SIGym)

### 1. Requerimientos de Hardware (Puesto de Recepción y Operación)
| Componente | Especificación Mínima | Especificación Recomendada | Justificación |
| :--- | :--- | :--- | :--- |
| **Equipo de recepción (PC)** | CPU 4 núcleos, 8 GB RAM, SSD 256 GB | CPU 6 núcleos, 16 GB RAM, SSD 512 GB | Operación fluida del navegador y control de acceso (< 2 s). |
| **Lector de código / carné** | Lector USB 1D/2D plug-and-play | Lector USB 2D/QR omnidireccional | Agiliza el registro de ingreso diario (CU-05). |
| **Impresora térmica (opcional)** | Térmica 58 mm USB | Térmica 80 mm USB/Red | Emisión rápida de comprobantes físicos de pago (CU-03). |
| **Conectividad** | Internet 20 Mbps simétrico | Internet 50 Mbps + respaldo móvil 4G | Garantiza disponibilidad del 99 % en horario operativo. |

### 2. Requerimientos de Software y Licenciamiento
| Capa | Tecnología seleccionada | Tipo de licencia | Justificación |
| :--- | :--- | :--- | :--- |
| **Sistema Operativo Servidor** | Ubuntu Server 24.04 LTS | Código abierto (sin costo) | Estabilidad, seguridad y bajo consumo de recursos. |
| **Backend / API REST** | Node.js LTS o Java (Spring Boot) | Código abierto (sin costo) | Alto rendimiento, comunidad activa y fácil mantenimiento. |
| **Frontend Web** | HTML5 / CSS3 / React o Vue | Código abierto (sin costo) | Interfaz responsiva para recepción y portal móvil de socios. |
| **Base de Datos** | PostgreSQL 16 | Código abierto (sin costo) | Integridad ACID, soporte nativo de `DECIMAL` y replicación. |
| **Servidor Web / Balanceador** | Nginx + Certbot (TLS/HTTPS) | Código abierto (sin costo) | Cifrado en tránsito y balanceo de carga. |
| **Pasarela de Pagos** | Wompi / Mercado Pago (API REST) | Comisión por transacción | Evita almacenar datos de tarjetas y cumple estándares PCI-DSS. |

### 3. Matriz Comparativa de Proveedores de Infraestructura (Alojamiento)
Se evaluaron 3 alternativas para alojar la aplicación y la base de datos (costos estimados mensuales en COP):

| Criterio (Peso) | Opción A: Servidor Físico Local (On-Premise) | Opción B: VPS Administrado (DigitalOcean / Hostinger) | Opción C: Nube Gestionada (AWS / GCP - Seleccionada) |
| :--- | :--- | :--- | :--- |
| **Inversión inicial** | Alta (~$4.500.000 COP en servidor + UPS) | Nula ($0 COP) | Nula ($0 COP) |
| **Costo mensual estimado** | Energía + mantenimiento (~$250.000 COP) | ~$180.000 COP/mes | ~$320.000 COP/mes |
| **Disponibilidad y respaldos (35 %)** | Baja (depende de luz/internet del local) | Media (respaldos semanales, 1 nodo) | Alta (99,9 %, réplica y respaldos diarios automáticos) |
| **Escalabilidad (25 %)** | Baja (requiere comprar hardware) | Media (escalado vertical manual) | Alta (escalado rápido según número de socios) |
| **Seguridad física y lógica (25 %)** | Responsabilidad total del gimnasio | Media (parches manuales) | Alta (cifrado en reposo, firewall gestionado, TLS) |
| **Facilidad de mantenimiento (15 %)** | Baja | Media | Alta |
| **Puntaje ponderado** | 62 / 100 | 78 / 100 | **92 / 100 (Recomendada)** |

### 4. Conclusión técnica
Se recomienda la **Opción C (Nube Gestionada)** porque cumple con el requisito de disponibilidad (RNF-03), protege los datos sensibles de salud con cifrado y respaldos automáticos (Ley 1581 de 2012) y elimina la inversión inicial en servidores físicos. Como alternativa económica inicial para el primer trimestre, puede iniciarse en la **Opción B (VPS)** con respaldos externos programados.
