
## Descripción de las Notebooks:


### 01_lectura_y_discovery

Esta Notebook de JupyterLab, contiene la lectura y procesamiento de dos conjuntos de datos.
Un DataSet con 1.600.000 registros y otro con 497 registros.

 * DataSet con 1.600.000 registros:

    * Luego de la lectura del archivo grande, se renombraron las columnas, para que sean mas representativos sus nombres.
    * Quedaron con los siguientes titulos:
        * Polarity	= 0-Negative / 4-Positive
        * ID = Identificación del Tweet
        * Date and Time = Fecha y Hora del posteo
        * Query =
        * User =
        * Text of the tweet
    * Como la columna Query tiene un unico valore (NO_QUERY), procedí a eliminarla.
    * Hay 1685 tweets duplicados, pero por ser una proporción muy pequeña del conjunto de datos (0,11%), elijo no hacer nada con ellos.
    *
    
 * DataSet con 497 registros:

    * Se renombraron columnas de la misma manera que el conjunto grande.
    * Se eliminó la columna Query, a pesar que en este conjunto si tiene valores diferentes, pero para dejarlo con la misma estructura que el anterior.
    * La columna Polarity, en este conjunto de datos, toma 3 valores diferentes:
        * 0-Negative
        * 2-Neutral
        * 4-Positive
                          
### 02_eda

Para la lectura de archivos en esta NoteBook, se desarrolló una función, para ordenar los datos, tal cual quedaron luego de las modificaciones incorporadas en la NB anterior.

    * Se observa mediante los gráficos, que el conjunto de datos grande, tiene repartida la polaridad de sentimientos en 50% y 50%.
    * Mientras que el conjunto pequeño, tiene 36,4% de comentarios Negativos, 35,6% de comentarios Neutrales, y un 28% de comentarios Positivos


### 03_preprocesamiento

Para utilizar posteriormente con TextBlob, se realizo la instalación de "spacy", y el paquete "en_core_web_sm"

Luego de la lectura del archivo con 1.600.000 registros, se procedió a generar los conjuntos para entrenar los modelos:

    * X quedó con 1599999 (conteniendo solo la columna "Text of the tweet"
    * y quedó con 1599999 etiquetas

Se crearon los subconjuntos de entrenamiento y test, quedando con esta cantidad de registros:

    * X_train / y_train = 1.119.999
    * X_test  / y_test  =   480.000

Para probar código, y no trabajar con un conjunto tan grande de datos, se continunó subdividiendo el conjunto X_train, aplicando la misma relacion 70%-30%, repitiendo el proceso 4 veces, quedando los subconjuntos, con las siguientes cantidades de registros:

    * X_train_2 / y_train_2 = 784.000
    * X_test_2  / y_test_2  = 336.000

    * X_train_3 / y_train_3 = 548.800
    * X_test_3  / y_test_3  = 235.200

    * X_train_4 / y_train_4 = 384.160
    * X_test_4  / y_test_4  = 164.640

    * X_train_5 / y_train_5 = 268.911
    * X_test_5  / y_test_5  = 115.248

Verificando que se mantenga la proporcionalidad de la distribución de las etquetas.

### 04_procesamiento_de_tweets

Como primer medida, se instalo la libreria TextBlob, para el procesamiento de lenguaje natural.

Luego realizo la carga de archivos, para realizar el tratamiento de los textos.

Comienzo con los subconjuntos mas pequeños creados anteriormente, donde les aplico el siguiente tratamiento a los textos:

    * Conversión a minúsculas
    * Eliminación de caracteres especiales   
    * Normalización de espacios
    * Análisis lingüístico
    * Filtrado y lematización

Utilizando la misma función que vimos en clase.

#### Predicciones con TexBlob

Al finalizar la limpieza de los textos, realice las predicciones con TextBlob



Cuando tuve los resultados, mediante un par de gráficos del valor de las predicciones, se ve claramente que el modelo concentra la mayoría de los resultados, en torno al cero, por el propio algoritmo de "peso" que le da a cada palabra durante el análisis.

Posteriormente apliqué una la función de clasificación, para normalizar en forma binaria las etiquetas, llevándolas nuevamente a los valores de los datos originales (0 para sentimientos Negativos, y 4 para sentimientos positivos). El criterio de asignación fue, predicción menor que sero, se clasificó como "Negativo" (0), y predicción mayor que cero, se clasificó como "Positivo" (4).

#### Reporte de clasificación TextBlob - con función de limpieza vista en clase.

TRAIN TextBlob
              precision    recall  f1-score   support

           0       0.59      0.73      0.65    134455
           4       0.65      0.50      0.57    134456

    accuracy                           0.62    268911
   macro avg       0.62      0.62      0.61    268911
weighted avg       0.62      0.62      0.61    268911

----------------------------------------------
TEST TextBlob
              precision    recall  f1-score   support

           0       0.59      0.73      0.65     57624
           4       0.65      0.50      0.57     57624

    accuracy                           0.62    115248
   macro avg       0.62      0.62      0.61    115248
weighted avg       0.62      0.62      0.61    115248



#### Predicciones Bolsa de Palabras (Bag of Words - BoW) + Bayes Multinomiales

Utilizando el mismo conjunto de datos reducido, con 268.911 tweets en el conjunto de entrenamiento, realice el proceso de vectorización.

Luego entrené el modelo MultinomialNB, con el conjunto de train reducido.

Obteniendo el siguiente reporte de clasificación:

#### Reporte de clasificación BoW - con función de limpieza vista en clase.

TRAIN BoW
              precision    recall  f1-score   support

           0       0.72      0.65      0.68    134455
           4       0.68      0.75      0.71    134456

    accuracy                           0.70    268911
   macro avg       0.70      0.70      0.70    268911
weighted avg       0.70      0.70      0.70    268911

----------------------------------------------
TEST BoW
              precision    recall  f1-score   support

           0       0.72      0.64      0.68     57624
           4       0.68      0.75      0.71     57624

    accuracy                           0.70    115248
   macro avg       0.70      0.70      0.70    115248
weighted avg       0.70      0.70      0.70    115248


#### Predicciones utilizando TF-IDF Regresión Logística

Por último, con este mismo conjunto de datos reducido, entrené un modelo TF_IDF con Regresión Logistica.


#### Reporte de clasificación TF-IDF Regresión Logística - con función de limpieza vista en clase.

TRAIN TF-IDF Regresión Logística
              precision    recall  f1-score   support

           0       0.73      0.64      0.68    134455
           4       0.68      0.77      0.72    134456

    accuracy                           0.70    268911
   macro avg       0.71      0.70      0.70    268911
weighted avg       0.71      0.70      0.70    268911

----------------------------------------------
TEST TF-IDF Regresión Logística
              precision    recall  f1-score   support

           0       0.50      0.37      0.42     57624
           4       0.50      0.63      0.56     57624

    accuracy                           0.50    115248
   macro avg       0.50      0.50      0.49    115248
weighted avg       0.50      0.50      0.49    115248


### 05_procesamiento_all_tweets_chunk

En esta notebook, para entrenar los modelos, con el conjunto total de datos, trabajé con fragmentos "chunk", para poder realizar la limpieza de texto en los 1.600.000 tweets.

Luego de realizar la limpieza de los conjuntos Train y Test (con 1.120.000 y 480.000 registros respectivamente), procedí a realizar las mismas tareas que realicé en la NB anterior, con el conjunto reducido de tweets.

#### Predicciones Bolsa de Palabras (Bag of Words - BoW) + Bayes Multinomiales - Conjunto completo de datos

#### Reporte de clasificación BoW - con todos los datos.

TRAIN BoW - con todos los datos
              precision    recall  f1-score   support

           0       0.72      0.63      0.67    559999
           4       0.67      0.75      0.71    560000

    accuracy                           0.69   1119999
   macro avg       0.69      0.69      0.69   1119999
weighted avg       0.69      0.69      0.69   1119999

----------------------------------------------
TEST BoW - con todos los datos
              precision    recall  f1-score   support

           0       0.71      0.63      0.67    240000
           4       0.67      0.75      0.71    240000

    accuracy                           0.69    480000
   macro avg       0.69      0.69      0.69    480000
weighted avg       0.69      0.69      0.69    480000


#### Predicciones utilizando TF-IDF Regresión Logística con todos los datos

#### Reporte de clasificación TF-IDF Regresión Logística con todos los datos

TRAIN TF-IDF Regresión Logística - Todos los datos
              precision    recall  f1-score   support

           0       0.73      0.62      0.67    559999
           4       0.67      0.77      0.71    560000

    accuracy                           0.69   1119999
   macro avg       0.70      0.69      0.69   1119999
weighted avg       0.70      0.69      0.69   1119999

----------------------------------------------
TEST TF-IDF Regresión Logística - Todos los datos
              precision    recall  f1-score   support

           0       0.60      0.51      0.55    240000
           4       0.57      0.65      0.61    240000

    accuracy                           0.58    480000
   macro avg       0.58      0.58      0.58    480000
weighted avg       0.58      0.58      0.58    480000



### 06_optimizacion_sin_emojis

En esta notebook, probe con otro metodo de limpieza de datos, donde no elimine algunas Stopwords que podrian ser influyentes para analisis de sentimiento:

Estas, se excluyeron de la limpieza: "no", "not", "never", "n't"


#### Reporte de clasificación BoW - con conjunto reducido.

TRAIN BoW
              precision    recall  f1-score   support

           0       0.72      0.65      0.68    134455
           4       0.68      0.75      0.71    134456

    accuracy                           0.70    268911
   macro avg       0.70      0.70      0.70    268911
weighted avg       0.70      0.70      0.70    268911

----------------------------------------------
TEST BoW
              precision    recall  f1-score   support

           0       0.72      0.64      0.68     57624
           4       0.68      0.75      0.71     57624

    accuracy                           0.70    115248
   macro avg       0.70      0.70      0.70    115248
weighted avg       0.70      0.70      0.70    115248


#### Reporte de clasificación TF-IDF Regresión Logística conjunto reducido

TRAIN TF-IDF Regresión Logística
              precision    recall  f1-score   support

           0       0.73      0.64      0.68    134455
           4       0.68      0.77      0.72    134456

    accuracy                           0.70    268911
   macro avg       0.71      0.70      0.70    268911
weighted avg       0.71      0.70      0.70    268911

----------------------------------------------
TEST TF-IDF Regresión Logística
              precision    recall  f1-score   support

           0       0.50      0.37      0.42     57624
           4       0.50      0.63      0.56     57624

    accuracy                           0.50    115248
   macro avg       0.50      0.50      0.49    115248
weighted avg       0.50      0.50      0.49    115248


### 07_optimizacion_con_emojis

En esta notebook, probe con otro metodo de limpieza de datos, donde a parte de no eliminar las Stopwords mencionadas en la NB anterior, tambien dejé los emojis en el conjunto de datos, transformandolos a texto, mediante la libreria "emoji":

Obteniendo estas métricas:

#### Reporte de Clasificación TextBlob - Conjuntos Reducidos con emoji

TRAIN TextBlob
              precision    recall  f1-score   support

           0       0.60      0.74      0.66    134455
           4       0.66      0.51      0.57    134456

    accuracy                           0.62    268911
   macro avg       0.63      0.62      0.62    268911
weighted avg       0.63      0.62      0.62    268911

----------------------------------------------
TEST TextBlob
              precision    recall  f1-score   support

           0       0.60      0.74      0.66     57624
           4       0.66      0.51      0.57     57624

    accuracy                           0.62    115248
   macro avg       0.63      0.62      0.62    115248
weighted avg       0.63      0.62      0.62    115248

#### Reporte de Clasificación TextBlob - Conjuntos completos con emoji

TRAIN TextBlob
              precision    recall  f1-score   support

           0       0.60      0.74      0.66    559999
           4       0.66      0.51      0.57    560000

    accuracy                           0.62   1119999
   macro avg       0.63      0.62      0.62   1119999
weighted avg       0.63      0.62      0.62   1119999

----------------------------------------------
TEST TextBlob
              precision    recall  f1-score   support

           0       0.60      0.74      0.66    240000
           4       0.66      0.51      0.57    240000

    accuracy                           0.62    480000
   macro avg       0.63      0.62      0.62    480000
weighted avg       0.63      0.62      0.62    480000


#### Reporte de Clasificación BoW + Bayes - Conjuntos reducidos con emoji

TRAIN BoW
              precision    recall  f1-score   support

           0       0.73      0.67      0.70    134455
           4       0.70      0.75      0.72    134456

    accuracy                           0.71    268911
   macro avg       0.71      0.71      0.71    268911
weighted avg       0.71      0.71      0.71    268911

----------------------------------------------
TEST BoW
              precision    recall  f1-score   support

           0       0.73      0.67      0.70     57624
           4       0.70      0.75      0.72     57624

    accuracy                           0.71    115248
   macro avg       0.71      0.71      0.71    115248
weighted avg       0.71      0.71      0.71    115248


#### Reporte de Clasificación BoW + Bayes - Conjunto completo de datos con emoji

TRAIN BoW
              precision    recall  f1-score   support

           0       0.73      0.67      0.70    559999
           4       0.69      0.75      0.72    560000

    accuracy                           0.71   1119999
   macro avg       0.71      0.71      0.71   1119999
weighted avg       0.71      0.71      0.71   1119999

--------------------------------------------------------
TEST BoW
              precision    recall  f1-score   support

           0       0.60      0.48      0.54    240000
           4       0.57      0.67      0.62    240000

    accuracy                           0.58    480000
   macro avg       0.58      0.58      0.58    480000
weighted avg       0.58      0.58      0.58    480000


#### Reporte de Clasificación TF-IDF Regresión Logística - Conjunto reducido con emojis

TRAIN TF-IDF Regresión Logística
              precision    recall  f1-score   support

           0       0.74      0.66      0.70    134455
           4       0.69      0.77      0.73    134456

    accuracy                           0.72    268911
   macro avg       0.72      0.72      0.72    268911
weighted avg       0.72      0.72      0.72    268911

----------------------------------------------
TEST TF-IDF Regresión Logística
              precision    recall  f1-score   support

           0       0.49      0.34      0.40     57624
           4       0.50      0.66      0.57     57624

    accuracy                           0.50    115248
   macro avg       0.50      0.50      0.48    115248
weighted avg       0.50      0.50      0.48    115248

#### Reporte de Clasificación TF-IDF Regresión Logística - Conjuntos completos con emojis

TRAIN TF-IDF Regresión Logística
              precision    recall  f1-score   support

           0       0.74      0.66      0.70    559999
           4       0.69      0.77      0.73    560000

    accuracy                           0.71   1119999
   macro avg       0.72      0.71      0.71   1119999
weighted avg       0.72      0.71      0.71   1119999

----------------------------------------------
TEST TF-IDF Regresión Logística
              precision    recall  f1-score   support

           0       0.59      0.48      0.53    240000
           4       0.56      0.67      0.61    240000

    accuracy                           0.58    480000
   macro avg       0.58      0.58      0.57    480000
weighted avg       0.58      0.58      0.57    480000


### 08 - Analisis_Sentimiento_Groq

En esta notebook, intente obtener las predicciones de un LLM, utilizando Groq con el modelo qwen/qwen3.8-27b

A pesar de haber intentado con un conjunto reducido, me saturaba el limite de consultas en Groq, y luego de 52 minutos lo cancelé.


### 09 - Analisis_sent_groq_10tokens

En esta NoteBook, hice otro intento con Groq, utilizando el mismo modelo, pero limitando los tokens.

La deje corriendo casi 19 horas, analizando el conjunto de Test completo (480.000 registros), y no avanzaba, por lo que también lo cancelé.


### 10 - Ollama

En esta NoteBook, instale el LLM Ollama de forma local, y probe de hacer predicciones sobre una muesta pequeña de Ttweets para medir los tiempos.

Utilicé el modelo "qwen2.5:7b".

=== Reporte Ollama (qwen2.5:7b) ===
              precision    recall  f1-score   support

           0       0.73      0.83      0.78       485
           4       0.82      0.71      0.76       515

    accuracy                           0.77      1000
   macro avg       0.77      0.77      0.77      1000
weighted avg       0.78      0.77      0.77      1000


### 11 - Ollama-2

En esta notebook, ajusté algunos parametros, y mande a predecir el modelo, con el conjunto completo de Tweets del conjunto de Test:

Completando la predicción en casi 10 horas.


### 12 - Ollama_analisis

En esta NB, realizo los análisis de las predicciones obtenidas con Ollama.

Y lo comparo contra TF-IDF

TF-IDF + Regresión Logística
              precision    recall  f1-score   support

           0     0.5210    0.4280    0.4699     57624
           4     0.5146    0.6064    0.5568     57624

    accuracy                         0.5172    115248
   macro avg     0.5178    0.5172    0.5133    115248
weighted avg     0.5178    0.5172    0.5133    115248

------------------------------------------------------
------------------------------------------------------
Qwen 2.5 (7B)
              precision    recall  f1-score   support

           0     0.8034    0.7632    0.7828     57624
           4     0.7745    0.8132    0.7934     57624

    accuracy                         0.7882    115248
   macro avg     0.7889    0.7882    0.7881    115248
weighted avg     0.7889    0.7882    0.7881    115248

