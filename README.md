# Lab 3 — BM25 y Evaluación de Búsqueda

Este repositorio contiene la implementación desde cero del modelo de recuperación de información BM25 y métricas de evaluación (P@K, R@K, MRR, MAP, NDCG@K). Además, incluye una comparación detallada contra un motor TF-IDF base.

## Requisitos Previos

Para ejecutar el notebook, necesitas tener Python 3.9 o superior instalado.

## Instrucciones para ejecutar el proyecto

1. **Crear un entorno virtual (opcional pero recomendado):**
   ```bash
   python -m venv venv
   ```

2. **Activar el entorno virtual:**
   - En Windows:
     ```bash
     .\venv\Scripts\activate
     ```
   - En Linux/Mac:
     ```bash
     source venv/bin/activate
     ```

3. **Instalar las dependencias necesarias:**
   ```bash
   pip install jupyter spacy
   python -m spacy download es_core_news_sm
   ```

4. **Ejecutar el Notebook:**
   Puedes iniciar Jupyter y abrir el archivo `Lab3_BM25_y_Evaluacion.ipynb`:
   ```bash
   jupyter notebook Lab3_BM25_y_Evaluacion.ipynb
   ```
   *O bien, si prefieres ejecutarlo todo automáticamente en la terminal (esto sobreescribirá el notebook con las salidas de ejecución):*
   ```bash
   jupyter nbconvert --to notebook --execute --inplace Lab3_BM25_y_Evaluacion.ipynb
   ```

## Notas Adicionales
- **No se modificó** el archivo `corpus_procesado.json`, tal como dictan las instrucciones.
- El archivo `AI_USAGE.md` documenta las partes del código donde se utilizó Inteligencia Artificial como apoyo y las contribuciones netas del estudiante.
