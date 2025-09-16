# 1. Análisis preliminar del problema
**Para el dataset seleccionado:** https://www.kaggle.com/datasets/muhammetvarl/laptop-price/data

1. En este caso estamos ante un problema de regresión, donde no buscamos mapear una muestra a una clase específica a partir de las caracteristicas de dicha muestra; sino que lo que se busca es asignar un valor númerico a la muestra, es decir, buscaremos que con el algoritmo aplicado se prediga un valor continuo basado en las características de la entrada. En este caso específico, el target o **variable objetivo que buscaremos predecir es el precio de una laptop** a partir sus especificaciones o componentes, como lo pueden ser su compañía, pantalla, cpu o gpu. 

2. En el dataset se nos dan las siguientes características sobre las laptops:
> - **Compañía:** Categórica nominal
> - **Producto:** Categórica nominal (de alta cardinalidad)
> - **Tipo:** Categórica nominal
> - **Pulgadas:** Numérica continua
> - **Resolución:** Categórica nominal (textual compleja)
> - **CPU:** Categórica nominal (de alta cardinalidad)
> - **RAM:** Ordinal (numérica discreta)
> - **Almacenamiento:** Categórica compuesta (multivaluada)
> - **GPU:** Categórica nominal (de alta cardinalidad)
> - **Sistema Operativo:** Categórica nominal
> - **Peso:** Numérica continua (mal representada)
> - **Precio en euros (target):** Numérica continua; es la variable objetivo/dependiente en el modelo de predicción

3. El dataset fue construido con información pública disponible en sitios de venta en línea y los catálogos de los fabricantes. Este incluye 1303 laptops con sus componentes y precios en euros. Cada registro corresponde a un modelo de laptop comercializado en Europa. El dataset fue limpiado y estandarizado manualmente, ya que:
> - Variables como RAM, Peso y Memoria estaban en formato mixto (números + unidades) y fueron uniformadas (ej. “8GB”, “2.1kg”).
> - Algunas columnas combinan información (ej. ScreenResolution incluye resolución y si es táctil; Memory combina HDD y SSD).

> El objetivo del dataset es servir como benchmark para educación con problemas de Machine Learning en predicción de precios. Por lo que, los datos no fueron generados ni simulados, sino recopilados de fuentes abiertas en línea (e-commerce y catálogos), limpiados y consolidados manualmente para crear un dataset estructurado.

# 2. Análisis Exploratorio de Datos (EDA)
Realice un EDA completo sobre el dataset:
- Distribuciones de las variables.
- Estadísticos descriptivos.
- Correlaciones entre variables.
- Relación entre variables predictoras y el target.

Cada gráfico o estadística debe ir acompañado de una interpretación detallada, en la cual explique qué información aporta al problema de ML. Utilice librerías como pandas, numpy, matplotlib y seaborn.

# 3. Procesamiento de Datos
Aplique buenas prácticas de procesamiento y limpieza de datos:
- Manejo de valores nulos.
- Codificación de variables categóricas.
- Normalización o estandarización si aplica.
- Reducción de dimensionalidad si se justifica.
Implemente un pipeline de procesamiento con scikit-learn. 

Divida los datos en X_train, X_val y X_test con proporciones
justificadas (ej. 70/15/15).
