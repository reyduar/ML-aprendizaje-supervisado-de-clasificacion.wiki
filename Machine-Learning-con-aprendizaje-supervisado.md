# Descripción del problema a solucionar

Clasificación del articulos por beats/subjects. 

Ejemplo:
`subjects: ["Advertising Industry", "Executive Editor"]`

# Objectivo

Con este trabajo se propone entrenar un modelo para clasificar automaticamente articulos de acuerdo a un conjunto de beats, utilizando la información de los articulos y evaluamos con un algoritmo de aprendizaje automatico supervisado para clasificación de texto, para nuestro caso el mejor algoritmo es el de "Maquina de Soporte Vectorial" (Support Vector Machine (SVM)) pues presenta mayor valor en la mineria de datos.

# Metodologia

Necesitamos familiarizarnos con la fuente de datos, conocer la estructura de un articulo, pre-procesar la información para implementar el algoritmo de clasificación y comenzar el desarrollo técnico del trabajo que se detalla a continuación;

1. Preparar una base de datos Mongo con la estructura de los datos procesadas para las primeras pruebas.

Ejemplo:
```
[
    {
      "headline": Here's Why The Advertising Industry Needs To Change,
      "body ": "I see something similar happening in the advertising industry. The advertising agencies are the banks. TV networks, Google and Facebook are the young, cocky mortgage brokers. And the business owners are the American people who will end up holding the bag. I’ve been concerned for a few months, but it really hit me after reading.."
    },
    {
      "headline": The Facebook and Google the Advertising Industries,
      "body ": "The Facebook and Google duopoly look to be squeezing their advertisers as much as they can, digging deeper and deeper to get more websites to show ads and people (maybe fake people) to see them"
    },
    {
      "headline": Questions for Jill Abramson, Executive Editor,
      "body ": "Jill Abramson, the executive editor of The New York Times, answered selected readers’ questions Wednesday and Thursday."
    }
  ]
```
2. Instalación de Python, el lenguaje principal utilizado en los scripts del proyecto.
3. Instalación y configuración de Jupyter notebook, donde realizaremos las tareas de programación.
4. Instalación de Pandas, librería que facilita y agiliza el análisis de datos con el lenguaje de programación Python.
5. Instalación de NLTK, una plataforma para construir programas con el lenguaje Python para trabajar con datos de lenguaje humano. Esta proporciona interfaces fáciles de usar con un conjunto librerías de procesamiento de texto para clasificación, división del texto en palabras, derivación, etiquetado, análisis y razonamiento semántico.
6. Obtener los articulos proporcionados por el dba del equipo.

El siguiente paso en el desarrollo del trabajo es el análisis del contenido de los articulos y la aplicación de técnicas de minería de texto, para esto se realizó los siguientes pasos:

1. Tomamos un conjunto de articulos y utilizando las librerías previamente instaladas, realizamos el procesamiento de los articulos. Esto incluye la tokenización, la eliminación de palabras vacías (palabras sin significado como artículos, pronombres, preposiciones, etc.), transformación de cada palabra en su raíz, filtrado de la raíz y la representación de características.

2. Clasificar manualmente las muestras de articulos utilizadas en el proyecto, con el propósito de tener un conjunto de entrenamiento clasificado correctamente.

3. Se toma los beats seleccionados para utilizarlas en el algoritmo.

4. El conjunto de datos entrenados se introduce en el sistema y se realiza pruebas con nuevos conjuntos de datos, con el fin de clasificar nuevas muestras.

5. Se debe calcular las métricas de precisión, exactitud y F-score, de los resultados obtenidos al aplicar el algoritmo.

6. Pruebas de funcionamiento del modelo de clasificación.

7. Análisis y mejora de los resultados.

# Algoritmos de aprendizaje automatico
* El Algoritmo Bayes Naive Multinomial
* Los arboles de decisión, 
* kNN,
* Support Vector Machine (SVM)

# Procesos de aprendizaje automatico

[![procesos-ml.png](https://i.postimg.cc/bvVvtg2z/procesos-ml.png)](https://postimg.cc/VSM1yjRT)

# Herramientas de desarrollo

* Anaconda (https://www.anaconda.com/distribution/) con python 3.7
* Junyper Notebook

# Packetes necesarios para ML
* scikit-learn
* pandas
* nltk
* matplotlib
* numpy

> Importante: Los paquetes se puede instalar directamente desde Junyper Notebook con el siguiente comando;

```
import sys
!{sys.executable} -m pip install nombre_paquete
```








