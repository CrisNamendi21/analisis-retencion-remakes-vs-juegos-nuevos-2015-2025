# Análisis de retención y aprobación: Remakes vs. Juegos Nuevos (2015–2025)

> **Estado del proyecto:**  En desarrollo — Fase 0 (Definición del alcance y configuración inicial)

---

##  Pregunta principal de investigación

> *¿Los remakes y secuelas de sagas clásicas realmente logran mantener más activos a los jugadores y sostener una mejor aprobación que los juegos totalmente nuevos del mismo género, o solo aprovechan el entusiasmo de las primeras semanas?*

### Sub-preguntas que guían el estudio

1. **El efecto del primer mes:** ¿Los *remakes* concentran casi toda su actividad en el primer mes de estreno (impulsados por la nostalgia) o siguen atrayendo compradores meses y años después igual o más que los juegos nuevos?
2. **¿Los fans sesgan la nota inicial?** Cuando pasa la emoción del lanzamiento y el juego llega a un público más neutral (6 meses o 1 año después), ¿cae más la aprobación en los *remakes* y secuelas o en los juegos totalmente nuevos?
3. **Compromiso proporcional:** Al comparar las horas jugadas frente a la duración real de la historia principal de cada título (para no comparar injustamente un juego de 10 horas con uno de 80), ¿los jugadores completan un mayor porcentaje en un *remake* clásico o en un juego nuevo?
4. **Caso de estudio en *Survival Horror*:** Tomando la saga *Resident Evil* como referencia frente a otros *remakes* del género (*Dead Space*, *Silent Hill*) y títulos de terror nuevos, ¿qué patrones medibles distinguen a los juegos que renacen con fuerza de los que pierden tracción rápido?

---

##  Alcance del universo de datos

Para garantizar comparaciones justas y un volumen de datos manejable pero técnicamente exigente, el estudio se acota bajo las siguientes reglas:

* **Ventana temporal:** Títulos lanzados entre **2015 y 2025**.
* **Volumen objetivo:** Dataset final limpio de entre **2 y 5 millones de reseñas** (suficiente para requerir optimización y procesamiento eficiente sin saturar el hardware local).
* **Grupos de comparación (3):**
  1. **Remakes** de títulos clásicos.
  2. **Secuelas** de sagas establecidas.
  3. **Juegos totalmente nuevos** (nuevas propiedades intelectuales).
* **Qué entra en el análisis:** Juegos **de pago**, enfocados en **un jugador (con campaña/historia principal)** dentro de **3 géneros clave**:
  1. Terror / *Survival Horror*
  2. Acción-Aventura
  3. RPG
* **Qué queda fuera a propósito:**
  * Juegos gratuitos (*Free-to-Play*).
  * Juegos estrictamente multijugador sin campaña principal.
  * Juegos de relleno o adaptaciones móviles simples.
  * Títulos con muy bajo volumen de reseñas (menos de 500–1,000 reseñas), para evitar porcentajes distorsionados.

---

##  Stack tecnológico previsto

* **Lenguaje:** Python
* **Gestor de paquetes y entornos:** `uv` (Astral)
* **Procesamiento y análisis de datos:** Polars
* **Visualización:** Matplotlib y Seaborn
* **Base de datos:** SQL *(gestor por definir; se evalúa SQL Server en Docker)*

---

*Nota: Este repositorio se irá actualizando conforme avancen las fases de recolección de datos, limpieza, modelado y publicación de hallazgos.*
