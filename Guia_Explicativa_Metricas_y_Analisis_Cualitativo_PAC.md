# Guía Metodológica de Preparación: Métricas de Aprendizaje y Análisis Cualitativo
**Programa Acción Climática (PAC) 2026 · Región de Antofagasta**

Este documento proporciona el marco conceptual, teórico y práctico para fundamentar y defender con solidez técnica los resultados del programa en reuniones presenciales y comités evaluadores.

---

## PARTE 1. Las Cuatro Métricas Analíticas de Trayectoria Formativa

Para caracterizar con rigor la trayectoria de aprendizaje en un diseño evaluativo **pretest–postest pareado sincrónico**, ninguna métrica aislada resulta suficiente. Cada indicador responde a una pregunta distinta y complementaria sobre la experiencia formativa:

```mermaid
flowchart LR
    M1["1. Puntaje Bruto y %<br>¿Dónde se ubica el nivel?"] --> M2["2. Delta Absoluto (Δ)<br>¿Cuánto se sumó en la escala?"]
    M2 --> M3["3. Estados de Transición<br>¿Cuál fue la dirección individual?"]
    M3 --> M4["4. Ganancia de Hake (G)<br>¿Qué fracción de la brecha se cerró?"]
```

---

### Métrica 1: Puntaje Bruto (0 a 5.0 pts) y Porcentaje de Logro Homologado (0% a 100%)

#### 1. Explicación
Es la cuantificación directa del número de reactivos contestados correctamente en el instrumento evaluativo, transformado linealmente a una escala porcentual universal:
$$\text{Porcentaje de Logro (\%)} = \left(\frac{\text{Puntaje Obtenido}}{\text{Puntaje Máximo Posible}}\right) \times 100$$
En la Línea Verde, donde el instrumento consta de 5 preguntas cerradas de opción múltiple, cada acierto equivale a 1.0 punto o al 20.0% de logro.

#### 2. Bondades para el análisis realizado
* **Interpretabilidad inmediata:** Permite a docentes, directivos escolares y evaluadores externos comprender instantáneamente el rendimiento basal de entrada (PRE) y de salida (POST) bajo el sistema de calificación habitual.
* **Base para la homologación:** Facilita comparar cohortes que rinden instrumentos con distinta cantidad de preguntas (por ejemplo, 5 reactivos en Línea Verde frente a 3 reactivos en Línea Azul) llevándolos a una métrica base común de 0% a 100%.

#### 3. Justificación teórica
Basada en la **Teoría Clásica de los Tests (TCT)**, asume que el puntaje observado ($X$) refleja el nivel de competencia o dominio temático ($V$) más un error de medición aleatorio ($e$). Proporciona la referencia estática de partida y llegada para verificar si el grupo domina los contenidos mínimos antes y después de la intervención.

#### 4. Breve ejemplo pedagógico
> Un estudiante de la Escuela República de Estados Unidos responde correctamente 2 de las 5 preguntas antes de la salida a terreno ($\text{PRE} = 2.0\text{ pts} \rightarrow 40\%$). Al finalizar el taller en terreno, acierta 4 de las 5 preguntas ($\text{POST} = 4.0\text{ pts} \rightarrow 80\%$). El puntaje bruto evidencia que duplicó su nivel de conocimiento explícito sobre los ecosistemas locales.

---

### Métrica 2: Delta Absoluto ($\Delta = \text{Postest} - \text{Pretest}$)

#### 1. Explicación
Es la diferencia aritmética lineal simple entre el puntaje final (POST) y el puntaje inicial (PRE) obtenido por el mismo participante en el mismo instrumento:
$$\Delta = \text{POST} - \text{PRE}$$
Se expresa en puntos directos o en puntos porcentuales (pp).

#### 2. Bondades para el análisis realizado
* **Cálculo directo del crecimiento numérico:** Informa de manera intuitiva cuántas preguntas más respondió correctamente un estudiante tras vivir la jornada formativa.
* **Transparencia en la rendición de cuentas:** Permite responder con sencillez qué tanto aumentó el promedio general de un equipo escolar sin necesidad de apelar a fórmulas estadísticas complejas.

#### 3. Justificación teórica
Proviene del paradigma de **evaluación de impacto pre-experimental pareada (diseño de medidas repetidas)**. Su premisa es que, al mantener constante al sujeto y el instrumento en un lapso breve (sincrónico durante el mismo día de terreno), el delta observado puede atribuirse directamente a la intervención pedagógica y no a factores externos de maduración biológica o escolaridad regular.

#### 4. Breve ejemplo pedagógico
> Un estudiante ingresa con 1 acierto ($20\%$) y egresa con 4 aciertos ($80\%$). Su delta absoluto es:
> $$\Delta = 80\% - 20\% = +60\text{ pp} \quad (+3.0\text{ preguntas adicionales correctas})$$
> El delta refleja un avance cuantitativo neto sustantivo derivado de la salida.

---

### Métrica 3: Distribución de Estados Individuales de Transición (Mejoró, Mantuvo, Retrocedió)

#### 1. Explicación
Es una variable categórica ordinal que clasifica la trayectoria individual de cada evaluación pareada en función del signo de su cambio:
* **Mejoró:** $\text{POST} > \text{PRE}$ ($\Delta > 0$).
* **Mantuvo (Consolidó):** $\text{POST} = \text{PRE}$ ($\Delta = 0$).
* **Retrocedió:** $\text{POST} < \text{PRE}$ ($\Delta < 0$).

#### 2. Bondades para el análisis realizado
* **Evita el enmascaramiento por promedios:** En grupos pequeños, un estudiante que sube mucho puede ocultar a tres que no cambiaron. Esta distribución visibiliza la trayectoria real de cada sujeto.
* **Permite detectar y aislar el Efecto Techo:** Discierne con precisión si un participante que "mantuvo" lo hizo porque no aprendió o porque ya había obtenido nota máxima en el pretest ($5/5$).
* **Genera la Tasa Favorable del Programa:** Suma las trayectorias donde hubo aprendizaje nuevo o consolidación sin pérdida conceptual ($\text{Mejoró} + \text{Mantuvo}$).

#### 3. Justificación teórica
Se sustenta en la **modelación de transiciones de estado de Markov aplicadas a la educación**. Reconoce que el aprendizaje no es solo una variable continua, sino un proceso cualitativo de cambio de estado cognitivo (adquisición, estabilidad o confusión temporal).

#### 4. Breve ejemplo pedagógico
> En un grupo de 10 estudiantes:
> * 6 aumentaron su puntaje (**Mejoraron**).
> * 3 sacaron 5/5 en la entrada y volvieron a sacar 5/5 en la salida (**Mantuvieron por Efecto Techo**).
> * 1 bajó de 4 a 3 aciertos por un descuido puntual en un distractor (**Retrocedió**).
> La tasa favorable es del **90%** ($6 + 3 = 9$), evidenciando que el 90% consolidó o expandió su aprendizaje.

---

### Métrica 4: Ganancia Normalizada de Hake ($g$)

#### 1. Explicación
Es la razón entre el aprendizaje efectivamente logrado y el aprendizaje máximo que el participante aún tenía pendiente por alcanzar:
$$g = \frac{\text{POST}\% - \text{PRE}\%}{100\% - \text{PRE}\%}$$
Clasificación estandarizada (Richard Hake, 1998):
* **Ganancia Alta:** $g \ge 0.70$ (se cerró el 70% o más de la brecha posible).
* **Ganancia Media:** $0.30 \le g < 0.70$ (impacto pedagógico estándar e interactivo).
* **Ganancia Baja:** $0.00 \le g < 0.30$ (metodologías tradicionales expositivas).
* **Sin Ganancia / Regresión:** $g < 0$.

#### 2. Bondades para el análisis realizado
* **Métrica adimensional libre de sesgo de longitud:** Permite comparar directamente instrumentos de 5 preguntas con instrumentos de 3 preguntas o escalas de rúbrica, ya que mide fracciones de brecha cerrada y no puntos brutos.
* **Elimina la ventaja artificial de puntajes bajos:** Un estudiante que sube de $1 \rightarrow 2$ tiene un delta de $+1$, pero solo cerró el $25\%$ de su brecha ($g = 0.25$). Un estudiante que sube de $4 \rightarrow 5$ también tiene un delta de $+1$, pero cerró el **$100\%$ de su brecha** ($g = 1.00$). Hake premia con justicia el esfuerzo de excelencia.

#### 3. Justificación teórica
Propuesta por el físico y educador **Richard Hake (1998)** en la Universidad de Indiana en su célebre estudio sobre 6.000 estudiantes de física. Es el estándar de oro internacional para investigación en enseñanza basada en interactividad y terreno (*Interactive Engagement* vs. *Traditional Lecture*).

#### 4. Breve ejemplo pedagógico
> * **Estudiante A (Línea Base Baja):** Entra con $20\%$ y sale con $60\%$.
>   $$g_A = \frac{60 - 20}{100 - 20} = \frac{40}{80} = \mathbf{0.50} \quad (\text{Ganancia Media})$$
> * **Estudiante B (Línea Base Alta):** Entra con $80\%$ y sale con $100\%$.
>   $$g_B = \frac{100 - 80}{100 - 80} = \frac{20}{20} = \mathbf{1.00} \quad (\text{Ganancia Alta Máxima})$$
> Ambos tuvieron un delta idéntico ($+40\%$ vs $+20\%$ en bruto favorecería engañosamente a A), pero Hake demuestra que el Estudiante B logró el impacto formativo máximo posible sobre lo que le faltaba por dominar.

---

## Tabla Resumen de Métricas Cuantitativas

| Métrica | ¿Qué pregunta responde? | Escala | Ventaja Principal | Límite Metodológico |
| :--- | :--- | :---: | :--- | :--- |
| **Puntaje Bruto / %** | ¿Cuánto sabe el alumno en cada momento? | 0 a 5 pts / 0 a 100% | Claridad e intuición inmediata. | No mide el cambio generado por la actividad. |
| **Delta ($\Delta$)** | ¿Cuántos puntos o porcentaje neto aumentó? | $-100\%$ a $+100\%$ | Fácil de explicar a público general. | Discrimina contra quienes ingresan con notas altas. |
| **Transición de Estado** | ¿Hacia dónde se movió la trayectoria de cada uno? | Mejoró / Mantuvo / Retrocedió | Visibiliza el efecto techo y la tasa favorable individual. | No indica la magnitud numérica del salto cognitivo. |
| **Ganancia Hake ($g$)** | ¿Qué proporción de su brecha real logró cerrar? | $-\infty$ a $1.00$ | Compara objetivamente grupos con distinto nivel inicial. | Sensible a fluctuaciones en muestras muy pequeñas. |

---

## PARTE 2. Técnica de Análisis Cualitativo: Maduración Semántica y Evidencia Textual de Terreno

Las pruebas de opción múltiple certifican si el estudiante reconoce la respuesta correcta entre varias alternativas, pero **no revelan cómo estructura mentalmente el fenómeno ambiental**. El análisis cualitativo resuelve esta limitación mediante el seguimiento longitudinal de la narrativa del estudiante.

```mermaid
flowchart TD
    Entrada["PRETEST (Entrada)<br>Lenguaje cotidiano / Mitos ecológicos"] --> Taller["EXPERIENCIA DE TERRENO PAC<br>Observación directa y mediación pedagógica"]
    Taller --> Salida["POSTEST (Salida)<br>Apropiación de léxico técnico y pensamiento ecosistémico"]
    Salida --> Analisis["MATRIZ DE MADURACIÓN SEMÁNTICA<br>Triangulación: Cuantitativo + Evidencia Textual"]
```

---

### 1. Explicación de la Técnica
La técnica consta de dos componentes complementarios aplicados a preguntas abiertas pareadas:

1. **Rastreo de Maduración Semántica:** Análisis sistemático de frecuencia y pertinencia en la incorporación de conceptos científicos clave (por ejemplo: paso de términos cotidianos como *"agua sucia"*, *"monte"* o *"bichos"* a conceptos disciplinares como *"humedal costero"*, *"especie nativa"* o *"descomponedores"*).
2. **Evidencia Textual de Terreno (Citas Pareadas Identificadas):** Extracción y contrastación de la respuesta textual exacta que redactó el mismo estudiante en la prueba de entrada frente a su respuesta en la prueba de salida.

---

### 2. Bondades para el análisis realizado en el Programa
* **Valida el impacto pedagógico cuando el número tiene efecto techo:** Si un estudiante sacó 5/5 en la prueba cerrada de entrada y 5/5 en la de salida (delta 0), la prueba cerrada no registra avance; sin embargo, en su redacción cualitativa se observa que pasó de una definición memorística simple a una explicación ecológica articulada de nivel superior.
* **Humaniza la rendición de cuentas:** Permite mostrar a los revisores y directivos la *voz viva* de los niños y jóvenes, otorgando credibilidad y profundidad al impacto reportado.
* **Evidencia la erradicación de mitos culturales:** Deja constancia de cómo la experiencia directa en terreno derriba prejuicios arraigados sobre el territorio local (como la noción de que el desierto es un espacio "muerto e inútil").

---

### 3. Justificación Teórica
Se fundamenta en dos grandes pilares de las ciencias del aprendizaje:

1. **Teoría Sociohistórica y Zona de Desarrollo Próximo (Lev Vygotsky):** 
   El lenguaje es la herramienta psicológica primaria del pensamiento. El paso de conceptos espontáneos (adquiridos informalmente en el hogar o barrio) a **conceptos científicos** estructurados ocurre mediante la interacción guiada con mediadores pedagógicos en un entorno real. La maduración semántica mide precisamente este tránsito.
2. **Teoría del Aprendizaje Significativo (David Ausubel):** 
   El aprendizaje real ocurre cuando el nuevo concepto se conecta sustantivamente con la estructura cognitiva previa (subsunsores), no de forma memorística arbitraria. Cuando el estudiante utiliza el nuevo vocabulario para explicar una experiencia vivenciada en el humedal o el litoral, demuestra anclaje cognitivo profundo.
3. **Triangulación Metodológica Concurrente (John Creswell):**
   La integración de métricas cuantitativas psicométricas con análisis cualitativo textual otorga **validez de constructo** robusta, compensando las debilidades inherentes de cada enfoque por separado.

---

### 4. Breve Ejemplo Concreto de Terreno (Línea Verde)

| Dimensión Conceptual | Evidencia Textual PRE (Entrada) | Evidencia Textual POST (Salida) | Análisis de Maduración Semántica |
| :--- | :--- | :--- | :--- |
| **Concepto de Humedal Costero** | *"Es un poso de agua cochina que se junta cerca de la playa y salen zancudos."* | *"Es un ecosistema de transición donde se mezcla agua dulce y salada, protegiendo aves migratorias como el gaviotín."* | **Salto cognitivo:** Pasa de un juicio de valor peyorativo y perceptual a una categorización ecológica funcional con vocabulario técnico. |
| **Percepción del Desierto de Atacama** | *"Es pura tierra seca donde no vive nada ni sirve pa' nada."* | *"Es un ecosistema árido muy frágil donde viven plantas y reptiles adaptados que debemos cuidar de la basura."* | **Salto actitudinal y epistémico:** Se extingue el mito del "vacío biológico"; surge la noción de adaptación, fragilidad y responsabilidad de conservación. |
| **Contaminación Lumínica y Cielos** | *"Que no se ven bien las estrellas cuando hay neblina o humo."* | *"El exceso de luz artificial mal orientada hacia arriba encandila a las aves nocturnas y arruina la observación astronómica."* | **Salto causa-efecto:** Comprende que la luz es un vector de polución antropogénica con dirección espacial e impacto en biodiversidad y ciencia. |

---

## Guion Rápido para la Exposición Oral en la Reunión Presencial

Si dispones de pocos minutos en la mesa evaluadora, sintetiza la defensa en esta secuencia lógica:

> 1. *"Para no quedarnos solo con una fotografía estática, medimos al mismo participante antes y después con **cuatro métricas complementarias**: el nivel absoluto (**puntaje y porcentaje**), el crecimiento lineal (**delta**), la trayectoria individual categorizada para aislar el efecto techo (**estados de mejoró/mantuvo**) y la eficiencia en el cierre de brechas (**Ganancia de Hake**)."*
> 
> 2. *"Como el 32% de los estudiantes y el 62% de los profesores ingresaron con notas casi perfectas, el delta lineal tradicional resultaba injusto para dimensionar el trabajo realizado. Al aislar a los participantes con margen real de mejora, constatamos que **el 68% de los estudiantes y el 67% de los docentes aumentaron efectivamente su nivel**."*
> 
> 3. *"Finalmente, para verificar que no se trataba solo de memorizar alternativas correctas en la prueba cerrada, aplicamos **análisis de maduración semántica a los testimonios escritos de terreno**. Los textos demuestran que los estudiantes no solo contestaron mejor: transformaron su lenguaje cotidiano en pensamiento ecológico, pasando de considerar los humedales como 'agua sucia' a defenderlos como 'ecosistemas de biodiversidad'."*
