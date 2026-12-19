# Bitácora Técnica y Registro de Decisiones

- **Proyecto:** Análisis de retención en remakes vs. juegos nuevos (2015–2025)
- **Estado del documento:** Estructura inicial lista para documentación (Fase 0)
- **Inicio de registro:** A partir de la tarea F0-04
- **Última actualización:** Pendiente

## Propósito de este documento

Este archivo funciona como la "caja negra" auditable del proyecto: un diario donde se registra cada decisión técnica desde que se evalúan las fuentes de datos hasta que queda listo el conjunto final para análisis. Su objetivo es que cualquier persona pueda entender qué datos entraron, qué se descartó, por qué se tomaron ciertas reglas y qué limitaciones existen antes de leer los resultados.

---

## 1. Auditoría de fuentes de datos

Registro de todas las bases de datos, archivos o APIs evaluadas antes de integrarlas al proyecto. Permite justificar qué fuentes se aprueban y cuáles se descartan por falta de calidad o cobertura.

| Fuente / Dataset | Origen / Plataforma | Rango de fechas | Columnas clave disponibles | Banderas rojas / Alertas | Decisión |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *Pendiente (F0-04)* | | | | | |

### Notas sobre fuentes descartadas

- *Espacio reservado para explicar brevemente por qué se rechazaron fuentes candidatas (por ejemplo: datos desactualizados, falta de horas jugadas, duplicados masivos o licencia restrictiva).*

---

## 2. Registro de filtros y embudo de filas

Control paso a paso del volumen de datos. Cada vez que se aplica una limpieza o filtro (ventana 2015–2025, juegos de pago, un jugador, géneros objetivo, mínimo de reseñas o eliminación de duplicados), se anota cuántas filas entran y cuántas salen hasta alcanzar el techo controlado de 2 a 5 millones de filas.

| Paso | Fecha | Regla o filtro aplicado | Filas de entrada | Filas eliminadas | Filas restantes | % retenido | Motivo técnico |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | *Pendiente* | Carga inicial de datos crudos | | | | | Punto de partida sin filtros |
| 02 | | | | | | | |

---

## 3. Decisiones de cruce, clasificación y traducción al español

Documentación de las reglas usadas para unir tablas distintas, etiquetar cada juego en su grupo correcto y mantener nombres claros y uniformes en español.

### 3.1 Cruce de fuentes (unión de tablas)

Registro de cómo se conectan distintas fuentes (por ejemplo, reseñas de jugadores con duración oficial de la campaña) y cómo se tratan los juegos que no coinciden automáticamente.

| ID | Fecha | Tablas involucradas | Clave de cruce | Regla aplicada | Manejo de casos sin coincidencia |
| :--- | :--- | :--- | :--- | :--- | :--- |
| CR-01 | *Pendiente* | | | | |

### 3.2 Reglas de clasificación de juegos

Criterios objetivos para asignar cada título a uno de los tres grupos de comparación (remake, secuela de saga clásica o juego nuevo) y resolver casos ambiguos (como diferenciar un *remaster* de un *remake*).

| ID | Fecha | Categoría o caso frontera | Criterio definitivo | Ejemplo dentro del dataset |
| :--- | :--- | :--- | :--- | :--- |
| CL-01 | *Pendiente* | | | |

### 3.3 Estandarización y traducción al español

Glosario de equivalencias entre nombres originales en inglés (columnas, géneros o estados) y las etiquetas definitivas en español que se usarán en tablas y gráficos.

| Término original | Traducción / Etiqueta oficial | Donde se aplica | Notas de uso |
| :--- | :--- | :--- | :--- |
| *Pendiente* | | | |

---

## 4. Riesgos y limitaciones conocidas

Registro transparente de sesgos en los datos, vacíos de información o límites técnicos que no pueden eliminarse por completo y deben considerarse al interpretar las conclusiones.

| ID | Fecha | Riesgo o limitación | Impacto posible en el análisis | Mitigación aplicada | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RL-01 | *Pendiente* | | | | |
