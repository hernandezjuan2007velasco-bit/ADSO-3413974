# Entrega G2-P2 · Modelo de datos normalizado, diccionario, seguridad y verificación del diseño

- **Proyecto formativo:** Sistema Integral para Gimnasios
- **Ficha:** 3413974 · Análisis y Desarrollo de Software (SENA)
- **Guía:** G2 · Diseño de la solución (Norma 220501095)
- **Carpeta destino en tu fork:** `02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P2-gimnasio/`
- **Aprendiz:** _[Escribe aquí tu nombre completo]_
- **Fecha:** _[Escribe aquí la fecha de entrega]_

## 1. Contenido de esta entrega
1. `01-Modelo-Datos-Normalizacion-y-Seguridad.md`: Modelo lógico relacional normalizado hasta 3FN, script SQL (DDL), diccionario de datos en `snake_case`, políticas de seguridad/privacidad (Ley 1581 de 2012), control de acceso por roles y estrategia de respaldo/disponibilidad.
2. `02-Informe-Verificacion-Diseno-y-Trazabilidad.md`: Informe de verificación del diseño, lista de chequeo con criterios verificables y severidad, matriz de trazabilidad directa e inversa, y registro de hallazgos priorizados.

## 2. Qué se reutilizó y qué se ajustó
- **Reutilizado:** MER conceptual de G1-P2 y artefactos de arquitectura de G2-P1.
- **Ajustado:** Se normalizó el esquema hasta 3FN (eliminando grupos repetidos, dependencias parciales y transitivas), se aplicó estándar `snake_case`, se usó `DECIMAL(12,2)` para valores monetarios y se documentaron políticas de protección de datos sensibles (valoraciones físicas).

## 3. Declaración de autoría y uso de IA
Declaro que este producto corresponde a mi proyecto formativo (*Sistema Integral para Gimnasios*) y que comprendo y puedo sustentar el modelo de datos, sus políticas de seguridad y la verificación realizada.  
**Uso de IA:** Se utilizó apoyo de inteligencia artificial para estructurar el DDL, el diccionario de datos y la lista de chequeo de verificación.
