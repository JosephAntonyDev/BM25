# Declaración de Uso de IA

## Asistente Inteligente Utilizado
- **Gemini** - Empleado como copiloto de programación y análisis.

## Componentes desarrollados con ayuda de IA

### Algoritmos y Estructuras de Datos
- Notebook `Lab2_Motor_de_busqueda.ipynb`: Utilizado como base de código para revisar los conceptos básicos de recuperación de información.
- Desarrollo de las funciones base de BM25: Construcción de `idf_bm25(coleccion)` y `bm25(doc_tokens, q_tokens, k1, b)`, así como la adaptación de la función de búsqueda principal `buscar_bm25(...)`.
- Programación de las métricas de evaluación de sistemas de IR (`precision_at_k`, `recall_at_k`, `mrr`, `average_precision`, y `ndcg_at_k`).
- Creación de las rutinas de evaluación `evaluar_motor(func_busqueda)` y `generar_comparativa(...)` para contrastar directamente los resultados de BM25 frente a TF-IDF y mostrar el porcentaje de diferencia entre ambos motores.
- Implementación de los bucles para el barrido de los parámetros `k1` y `b`, para observar variaciones en los puntajes y ayudar en la selección final.

### Anexos
- Este mismo archivo `AI_USAGE.md`registro del uso de IA en este laboratorio.

---

## Contribución del Estudiante

### Lógica y Decisiones Analíticas
- Se optó por restringir el uso de la biblioteca `spaCy` exclusivamente al preprocesamiento de textos (tokenización y normalización), manteniendo los cálculos matemáticos (TF-IDF, BM25, Similitud Coseno, Métricas) completamente nativos en Python, cumpliendo con las reglas del laboratorio.
- Se elaboraron manualmente los juicios de relevancia (`qrels`) asignando valores de 0 a 3 a los documentos de acuerdo a las consultas seleccionadas, evaluando semánticamente cada documento.
- Se seleccionó BM25 como el modelo definitivo y NDCG@5 como la métrica clave para justificarlo, debido a su importancia en sistemas de ranking.

### Interpretación de Resultados
- Análisis profundo de las discrepancias entre las métricas de evaluación obtenidas. Se observó que, aunque el "Recall" y "Precision" se mantenían, el ordenamiento interno mejoraba significativamente con BM25.
- Comprobación empírica de cómo la longitud de los documentos y los hiperparámetros de BM25 afectan los scores.

### Informe Final
- Redacción de todas las justificaciones en formato Markdown dentro del notebook, apoyándose en los resultados matemáticos reales que arrojaron las evaluaciones.
