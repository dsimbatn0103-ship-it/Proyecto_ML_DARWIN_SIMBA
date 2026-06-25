# Proyecto_ML_DARWIN_SIMBA
Proyecto Final ML Darwin Simba

# Verificación de Claim-Evidence en sistemas RAG (proyecto de clase)

Este es mi proyecto final de la materia. La idea es entrenar un modelo que, dado un *claim* (una afirmación) y una *evidencia*, decida si la evidencia:

- la **apoya** (SUPPORTS),
- la **contradice** (REFUTES), o
- **no alcanza** para decir nada (NOT_ENOUGH_INFO).

Básicamente es un problema de clasificación de texto en 3 clases, que en la literatura le dicen NLI (Natural Language Inference). Lo aterricé al dominio de **ciberseguridad** porque me pareció más interesante que usar los datasets típicos, y porque encaja con la idea de verificar lo que responde un sistema RAG antes de creerle.

Todo está en el notebook `final_class.ipynb`.

## ¿De dónde salieron los datos?

Aquí va una aclaración honesta: los datos son **sintéticos**, los generé con ChatGPT pidiéndole pares claim-evidence de eventos de ciberseguridad. Son dos archivos:

- `cyber_train_3000_balanced_unique2.csv` → 3000 filas, **balanceado** (1000 por clase). Es para entrenar.
- `cyber_test_1000_imbalanced_unique2.csv` → 1000 filas, **desbalanceado** (700 SUPPORTS, 200 NOT_ENOUGH_INFO, 100 REFUTES). Es para evaluar.

La gracia de esto es que entreno con datos balanceados (para que el modelo vea las 3 clases por igual) pero evalúo con datos desbalanceados, que se parecen más a lo que pasaría en la vida real. Por eso la métrica que más miro es el **F1-macro** y no el accuracy, porque el accuracy se infla solito cuando una clase es mayoría.

Ah, y revisé que no hubiera *data leakage* (que no se repitieran los mismos pares entre train y test). Salió 0 de 1000, así que todo limpio.

## ¿Qué hace el notebook? (paso a paso)

Lo organicé más o menos así:

1. **Imports y setup** – nada raro, instalo spaCy y bajo recursos de NLTK.
2. **Carga de datos** – leo los dos CSV.
3. **EDA** – miro si está balanceado, cuento palabras, hago una especie de nube de palabras y veo las palabras más frecuentes por clase.
4. **Preprocesamiento** – aquí está la parte de la que estoy más orgulloso: limpio el texto, lematizo en español con spaCy y **normalizo entidades**. O sea, en vez de dejar cosas como `CVE-2021-44228`, `10.0.0.5` o `FW-75` (que son únicas y no se repiten nunca), las reemplazo por un tipo: `cveid`, `ipaddr`, `assetid`, etc. Así el TF-IDF no desperdicia dimensiones en basura irrepetible.
5. **TF-IDF** – convierto el texto a números con TF-IDF, usando unigramas y bigramas.
6. **Pipelines** – armo 2 modelos con `Pipeline` de sklearn: Regresión Logística y un SVM calibrado.
7. **Optimización de hiperparámetros** – busco el mejor `C` con GridSearch + validación cruzada repetida.
8. **Comparación estadística** – comparo los 2 modelos con un test de Wilcoxon para no elegir "a ojo".
9. **Evaluación final** – mido en el test bloqueado (el desbalanceado) que no toco hasta el final.
10. **t-SNE** – proyecto todo a 2D para ver qué tan separadas están las clases.
11. **Conclusiones**.

## ¿Cómo lo corro?

Necesitas Python con estas librerías (las típicas de ML + NLP):

```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy nltk spacy
python -m spacy download es_core_news_sm
```

Después solo:

1. Pon los dos CSV en la misma carpeta que el notebook.
2. Abre `final_class.ipynb` en Jupyter / VS Code / Colab.
3. Corre todas las celdas de arriba hacia abajo (Run All).

Ojo: la celda de la comparación estadística usa 10 folds × 10 repeticiones = 100 ejecuciones, así que se tarda un rato. Si tu compu sufre, bájalo a 5×2 (está comentado en el código).

## Resultados (los números que me salieron)

El mejor modelo terminó siendo la **Regresión Logística** (con C = 0.1). Esto fue lo que dio en el test:

- Accuracy: **0.79**
- F1-macro: **0.73**
- AUC-ROC: **0.95** (esto me sorprendió, está bien alto)

Lo curioso es que el AUC sale altísimo (el modelo *ordena* muy bien las clases) pero el F1 se queda en 0.73. Después entendí que no es contradicción: el AUC no depende del umbral y el F1 sí.

Por clase, SUPPORTS le sale muy bien (precisión 0.97), pero le cuesta más REFUTES y sobre todo NOT_ENOUGH_INFO, que es la clase "rara" que se confunde con todo. El t-SNE lo dejó clarísimo: los puntos de NOT_ENOUGH_INFO no forman un grupito propio, están desperdigados encima de las otras clases.

Sobre los 2 modelos: el Wilcoxon dio que la Regresión Logística es "significativamente mejor" que el SVM, pero la diferencia real es de como 0.008, o sea casi nada. Me sirvió para aprender que significativo estadísticamente no es lo mismo que importante en la práctica.

## Lo que aprendí / qué mejoraría

- TF-IDF está bien como punto de partida, pero **no entiende el significado ni la negación**, que es justo lo difícil de esta tarea (distinguir "la evidencia confirma" de "la evidencia NO confirma").
- La curva de aprendizaje me dijo que el problema es de *sesgo*, no de falta de datos. O sea, meterle más filas no va a ayudar mucho.
- Si tuviera más tiempo, lo siguiente sería cambiar el TF-IDF por **embeddings semánticos** (algo tipo `sentence-transformers` multilingüe, porque mis datos están en español). Eso debería ayudar bastante con la clase NOT_ENOUGH_INFO.
- Y obvio, probar con datos reales y no sintéticos, porque los sintéticos son demasiado "limpios" y seguro en la realidad le iría peor.

## Archivos

```
.
├── final_class.ipynb                          # el notebook con todo
├── cyber_train_3000_balanced_unique2.csv      # datos de entrenamiento
├── cyber_test_1000_imbalanced_unique2.csv     # datos de prueba
└── README.md                                  # esto que estás leyendo
```

---

*Proyecto hecho para la materia de Machine Learning. Algunas partes del código (t-SNE, learning curve) las armé con ayuda de ChatGPT y lo dejé anotado en el notebook como comentarios.*
