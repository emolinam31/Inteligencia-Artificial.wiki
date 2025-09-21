# 1. Análisis preliminar del problema
**Para el dataset seleccionado:** https://www.kaggle.com/datasets/muhammetvarl/laptop-price/data
## a) Tipo de Problema
En este caso estamos ante un problema de regresión, donde no buscamos mapear una muestra a una clase específica a partir de las caracteristicas de dicha muestra; sino que lo que se busca es asignar un valor númerico a la muestra, es decir, buscaremos que con el algoritmo aplicado se prediga un valor continuo basado en las características de la entrada. En este caso específico, el target o **variable objetivo que buscaremos predecir es el precio de una laptop** a partir sus especificaciones o componentes, como lo pueden ser su compañía, pantalla, cpu o gpu. 

## b) Clasificación de caracteristicas por tipo de variable
En el dataset se nos dan las siguientes características sobre las laptops:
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

## c) Investigación 
El dataset fue construido con información pública disponible en sitios de venta en línea y los catálogos de los fabricantes. Este incluye 1303 laptops con sus componentes y precios en euros. Cada registro corresponde a un modelo de laptop comercializado en Europa. El dataset fue limpiado y estandarizado manualmente, ya que:
> - Variables como RAM, Peso y Memoria estaban en formato mixto (números + unidades) y fueron uniformadas (ej. “8GB”, “2.1kg”).
> - Algunas columnas combinan información (ej. ScreenResolution incluye resolución y si es táctil; Memory combina HDD y SSD).

El objetivo del dataset es servir como benchmark para educación con problemas de Machine Learning en predicción de precios. Por lo que, los datos no fueron generados ni simulados, sino recopilados de fuentes abiertas en línea (e-commerce y catálogos), limpiados y consolidados manualmente para crear un dataset estructurado.

# 2. Análisis Exploratorio de Datos (EDA)
## Distribuciones de las variables.
### Compañias
### <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/6e35f614-be7d-4a61-8b8f-fb0d452dcefb" />
Interpretación: 
El mercado dentro de nuestro dataset esta dominado principalmente de las compañias: Dell, Lenovo, HP y Asus. Esto abarcando un aproximado del 75% del dataset trabajado.
### Inches
### <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/15408879-d1e9-463f-9091-1dfc474360ae" />
Interpretación:
15.6 pulgadas es el tamaño dominante con 670 laptops (>50% del dataset), por lo que se asume como el estándar de la industria para laptops de uso general.
### Sistema Operativo
### <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/dd3b0d55-c404-49bd-89c0-2fac2ed87a95" />
Interpretación:
Windows 10 domina absolutamente con 1070 laptops (~82% del dataset).

### Precio en Euros
### <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/fcd605b0-3af9-4560-b1d5-570275278c2f" />
Interpretación:
El mercado está claramente orientado al segmento medio-bajo (400-1000€), El pico en 400-600€ sugiere que el mercado en nuestro dataset es para usuarios típicos (estudiantes, oficina).

### Tipo de Laptop
### <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/a63204e1-cce9-4799-8cae-b84adfc32005" />
Interpretación: 
Notebooks tradicionales siguen siendo el estándar del mercado (más de la mitad del dataset), Fuerte presencia del segmento premium/especializado (Gaming + Ultrabook = ~30%).


### Peso
### <img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/5a6afe13-b8b5-4532-9175-387d2969b36c" />
Interpretación:
Distribución multimodal con varios picos distintos, La distribución multimodal refleja la segmentación clara del mercado por categorías.
Pico principal: Alrededor de 1.2-1.4 kg con ~120 laptops.

## Grafica De Correlaciónes
### Correlación entre variables numericas
### <img width="640" height="355" alt="image" src="https://github.com/user-attachments/assets/2236cf07-d2d3-4acc-9327-7d8378c467d3" />
Interpretación:

Correlaciones MUY FUERTES (>0.7):
Las variables SSD (almacenamiento) y RAM presentan coeficientes de correlación de 0.92 y 0.74 respectivamente con el precio. Adicionalmente, de manera arbitraria, incluiremos la variable Company (fabricante) como variable categórica relevante.
Por lo tanto, nuestro conjunto de variables predictoras estará conformado por:

Company (variable categórica)
RAM (variable numérica)
SSD (variable numérica)

A partir de este punto, iniciamos el proceso de modelado para relacionar estas variables predictoras con nuestra variable objetivo (Price_euros).

## Relación entre variables predictoras y el target.
### Precio segun compañia
### <img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/05b10e15-8f62-4b3c-a780-b4655402d55f" />
Interpretación: 
Segmentación clara por marca:
Gaming (Razer, MSI) → precios más altos
Premium (Apple, Microsoft) → consistentemente caros
Mainstream (Dell, HP, Lenovo) → mayor diversidad
Estrategias de mercado:
Marcas chinas (Xiaomi, Huawei, Chuwi): competencia en precio
Marcas tradicionales (Dell, HP): cobertura total del mercado
Especialistas (Razer, Apple): nichos premium
La variable Company es efectivamente un predictor relevante del precio, con claras diferencias entre segmentos de mercado.

### Precio Según RAM
### <img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/1a5925f7-699f-4145-88b6-ccbb7c7aef87" />
Interpretación: 
Relación exponencial:
Cada duplicación de RAM aumenta el precio en ~60-80%
Salto significativo después de 16GB (uso profesional)
Puntos de inflexión:
Puntos de inflexión
8GB → 16GB: salto de consumidor a profesional
16GB → 32GB: salto a especializado/entusiasta
32GB → 64GB: nicho ultra-profesional

Confirmamos su rol como variable predictoria.

### Precio segun SSD 
### <img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/487e15a0-1059-4332-8e74-afb8f26b1f20" />
Interpretación:
Saltos de precio significativos:

0 → 128GB: +70% (HDD a SSD)
256 → 512GB: +40% (estándar a profesional)
512 → 1TB: +60% (profesional a premium)

Distribución bimodal:

Grupo 1: Laptops sin SSD o SSD pequeños (≤128GB)
Grupo 2: Laptops con SSD sustanciales (≥256GB)

Puntos críticos del mercado:

128GB: mínimo viable para SSD principal
256GB: sweet spot actual (mejor relación precio/capacidad)
512GB: estándar profesional emergente
1TB+: premium/especializado

Confirmamos su rol como variable predictoria

# 3. Procesamiento de Datos
Aplique buenas prácticas de procesamiento y limpieza de datos:
- Manejo de valores nulos.
- Codificación de variables categóricas.
- Normalización o estandarización si aplica.
- Reducción de dimensionalidad si se justifica.
Implemente un pipeline de procesamiento con scikit-learn. 

Divida los datos en X_train, X_val y X_test con proporciones
justificadas (ej. 70/15/15).

# 4. Entrenamiento de modelos
## Resultados en metricas de entrenamiento
### RandomForest
### <img width="623" height="107" alt="image" src="https://github.com/user-attachments/assets/16f9a4c4-9025-4688-93cb-d38fdf17a303" />
------------------------------
### KNN
### <img width="590" height="94" alt="image" src="https://github.com/user-attachments/assets/9373fbcc-6688-4001-b8e7-de4edcc64694" />
------------------------------
### DNN 
### <img width="623" height="94" alt="image" src="https://github.com/user-attachments/assets/f607e204-8d2d-42bf-8979-de1f4dfa5d1b" />

## Tabla comparativa en Test
## <img width="688" height="281" alt="image" src="https://github.com/user-attachments/assets/08ff3b5c-c356-4150-9d2c-f9491bab57c4" />

## Modelo con con mejor desempeño
RandomForest fue el modelo con mejor desempeño en test, con un R² = 0.7931 en el conjunto de test, seguido de Ridge (0.7627) y DNN (0.7497). También tiene el menor MAE (210.48€) y RMSE (343.60€) en test.

Mientras que en entrenamiento y validación se puede apreciar que fueron otros modelos los que obtuvieron un mejor desempeño, como: el KNN, aunque el random forest tuvo unas "puntuaciones" o métricas muy similares.
## Overfitting o underfitting presente?
### Overfitting
- KNN: Muestra overfitting severo

Entrenamiento: R² = 0.988 (excelente)
Validación: R² = 0.783 (caída significativa)
Test: R² = 0.646 (caída drástica)
- RandomForest: Overfitting moderado

Entrenamiento: R² = 0.962
Validación: R² = 0.859 (caída notable)
Test: R² = 0.793 (caída adicional)

## Mejor modelo para producción 
RandomForest seria la seleccion debido a:
1. Mejor performance en test: R² = 0.793 y menores errores (MAE y RMSE)
2. Interpretabilidad: Permite analizar importancia de features
3. Robustez: Maneja bien valores atípicos y missing values
4. Overfitting manejable: Aunque presenta overfitting, su rendimiento en test sigue siendo el mejor






# 5. Prueba con muestra artificial.
**La muestra artificial definida es la siguiente:**

<img width="1006" height="394" alt="Captura de pantalla 2025-09-21 a la(s) 14 31 47" src="https://github.com/user-attachments/assets/dc3ddb59-aa2f-4211-b370-92e0f35f5434" />

**Resultado:**
<img width="1110" height="79" alt="Captura de pantalla 2025-09-21 a la(s) 14 32 06" src="https://github.com/user-attachments/assets/a56781c8-a5cb-482b-9c83-f0e932f2de8c" />


**¿Tiene sentido?**
Las características definidas para la laptop nos llevan a concluir que esta es una de "alta gama" debido a: su marca (Dell), su modelo (Ultrabook), su resolución (4k), su RAM (16GB) y su almacenamiento (SSD de 1024 GB). Estas son características propias de una laptop que debería tener un precio alto; sobre todo si consideramos la matriz de correlaciones presentada, donde las características que más incidencia tienen en el precio son la RAM, almacenamiento, y resolución; al igual que si consideramos la marca definida. Por lo tanto, el precio predicho de 2456 euros, es uno razonable para una laptop con estas especificaciones.

**¿Qué pasaría si modificaramos una o más variables?**
En caso de que deseemos cambiar alguna de las variables definidas en la muestra artificial, el modelo volverá a preprocesar y estimar con esos nuevos valores. Por lo que podremos "jugar" con estas para buscar obtener resultados o predicciones diferentes en el precio, ya que si volvemos a la muestra en una de "gama baja", se podría suponer que el precio predicho disminuiría considerablemente.

# 6. Investigación de estrategias alternativas.
## Posibles Estrategias
### *K-Fold*
- Divide los datos en k particiones del mismo tamaño; en cada iteración usa una partición como validación y el resto para entrenar, rotando hasta usar todas.
- Promedia la métrica obtenida en las k ejecuciones, lo que reduce la varianza asociada a una sola separación.
- Permite estimar incertidumbre (varianza/desviación de la métrica) y facilita seleccionar hiperparámetros explorando distintas opciones en cada pliegue.
- Con k=5 o k=10 suele equilibrar bien sesgo/varianza y costo computacional; con 1303 muestras, cada pliegue tendría ~260 o ~130 ejemplos respectivamente, suficiente para una evaluación estable.

### *Leave-One-Out (LOOCV)*

- Caso límite donde k = número de observaciones; entrena 1303 modelos dejando una muestra fuera cada vez.
- Usa casi todos los datos para entrenar en cada iteración, por lo que el sesgo estimado es muy bajo; la métrica promedio es cercana a evaluar en datos verdaderamente nuevos.
- Coste computacional alto: 1303 entrenamientos por cada algoritmo/hiperpar configurado. Aun así, si los modelos son ligeros (p.ej., regresiones lineales), puede ser factible; si son pesados (ensembles, redes) resultará costoso.
- Menor varianza que hold-out pero puede ser muy sensible a outliers concretos (cada iteración se evalúa en un único punto).

## Aplicabilidad a nuestro dataset laptop_price.csv
### *K-Fold* 
Esta estrategia es totalmente apropiada; elegir k=5 o k=10 daría estimaciones robustas sin exceder los recursos.
### *LOOCV*
Esta estrategia tambien se puede aplicar, sin embargo esta estrategia evaluaría correctamente si el tiempo de entrenamiento de nuestro modelo lo permite; para algoritmos costosos o múltiples rondas de tuning puede ser impráctico. Por lo que podemos decir que para nuestro dataset no es completamente recomendado.

## Beneficios frente a train/val/test.
- Reduce la dependencia de una sola partición: una división única puede sobreestimar o subestimar el desempeño según el azar; LOOCV promedia múltiples particiones.
- Usa más datos para entrenamiento por iteración (especialmente LOOCV), lo que suele mejorar la calidad de los modelos finales y la estabilidad de los hiperparámetros elegidos.
- Proporciona intervalos de desempeño (media ± desviación), útiles para comparar modelos con más rigor estadístico.
El esquema tradicional es más rápido y sencillo; sigue siendo útil cuando el dataset es muy grande o el tiempo/calculo es crítico. En datasets medianos como este, K-Fold ofrece una relación costo-beneficio superior, mientras que LOOCV se reserva para casos con pocas muestras o modelos muy baratos.