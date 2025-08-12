# Solución Problema 1 (Agente de Búsqueda):
## Paso 1: Selección del problema
Para la elaboración de la primera parte de este trabajo, decidimos enfrentarnos a un problema de solución de rompecabezas, específicamente del 8-puzzle utilizando un agente de inteligencia artificial y un algoritmo de búsqueda que mencionaremos en la siguiente sección de esta wiki. 

El problema del 8-puzzle consiste en que, a partir de un tablero de 3x3 con 9 casillas de las cuales en 8 de ellas hay un número (del 1 al 8 claramente) y la casilla restante se encuentra vacía (que para efectos de un más fácil entendimiento lo representaremos con un 0); se deben mover los números o las casillas buscando alcanzar el estado final deseado. Por ejemplo:

```plaintext
1   2   3             1   2   3
4   0   6   -> ... -> 4   5   6
7   5   8             7   8
```


Por lo que, a partir de esto, podemos inferenciar que será posible resolver este problema usando algunos de los algoritmos de búsqueda informada y no informada, vistos en clase, como el DFS, el BFS o el A*; al igual que otros que aun no hemos visto pero que posiblemente sean más óptimos para alcanzar la solución deseada, como el "Branch and Bound".


## Paso 2: Justificación del algoritmo
Teniendo en cuenta el problema elegido, para la realización de este trabajo vamos a tener en cuenta los siguientes 3 algoritmos:
1. **Breadth First Search (DFS):** es un algoritmo que nos permite explorar todos los nodos yendo por niveles de profundidad, es decir, 

* **Completitud:** Este visita todos los nodos del árbol; sin embargo,
* **Optimalidad:**
* **Complejidad en Memoria:** O(n!).
* **Complejidad Temporal:** O(n!).

2. A* Search:
3. Branch and Bound: 


## Paso 3: Definición del espacio de estados

## Paso 4: Diseño de la heurística

## Paso 5: Desarrollo del código

## Paso 6: Presentación de resultados