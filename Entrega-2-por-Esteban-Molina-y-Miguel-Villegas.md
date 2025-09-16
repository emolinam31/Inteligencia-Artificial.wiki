# 1. Análisis preliminar del problema
**Para el dataset seleccionado:**

*  Determine si se trata de un problema de clasificación o regresión.
Justifique su respuesta e indique claramente el target (variable
objetivo).

*  Clasifique las características en tipos de variables (numéricas,
categóricas, binarias, ordinales, etc.).

*  Investigue y explique el protocolo de adquisición y/o generación de
datos que siguieron los investigadores.

1. En este caso estamos ante un problema de regresión, donde no buscamos mapear una muestra a una clase específica a partir de las caracteristicas de dicha muestra; sino que lo que se busca es asignar un valor númerico a la muestra, es decir, buscaremos que con el algoritmo aplicado se prediga un valor continuo basado en las características de la entrada. En este caso específico, el target o variable objetivo que buscaremos predecir es el precio de una laptop a partir sus especificaciones o componentes, como lo pueden ser su compañía, pantalla, cpu o gpu. 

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
> - **Precio en euros (target):** Numérica continua; es la variable objetivo/dependiente en el modelo de predicción (regresión=)