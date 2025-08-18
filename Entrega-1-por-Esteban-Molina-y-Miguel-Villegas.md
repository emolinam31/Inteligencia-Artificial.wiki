# Solución Problema 1 (Agente de Búsqueda):
## Paso 1: Selección del problema
Para la elaboración de la primera parte de este trabajo, decidimos enfrentarnos a un problema de solución de rompecabezas, específicamente del 8-puzzle utilizando un agente de inteligencia artificial y un algoritmo de búsqueda que mencionaremos en la siguiente sección de esta wiki. 

El problema del 8-puzzle consiste en que, a partir de un tablero de 3x3 con 9 casillas de las cuales en 8 de ellas hay un número (del 1 al 8 claramente) y la casilla restante se encuentra vacía (que para efectos de un más fácil entendimiento lo representaremos con un 0); se deben mover los números o las casillas buscando alcanzar el estado final deseado. Por ejemplo:

```plaintext
1   2   3               1   2   3
4   0   6   -> ... ->   4   5   6
7   5   8               7   8   0
```


Por lo que, a partir de esto, podemos inferenciar que será posible resolver este problema usando algunos de los algoritmos de búsqueda informada y no informada, vistos en clase, como el DFS, el BFS o el A*; al igual que otros que aun no hemos visto pero que posiblemente sean más óptimos para alcanzar la solución deseada, como el "Branch and Bound".

***

## Paso 2: Justificación del algoritmo
Teniendo en cuenta el problema elegido, para la realización de este trabajo vamos a tener en cuenta los siguientes 3 algoritmos:
1. **Breadth First Search (DFS):** Es un algoritmo que nos permite explorar todos los nodos yendo por niveles de profundidad, es decir, primero revisa la raíz, luego revisa todos los hijos de la raíz, luego todos los hijos de los hijos de la raíz, y así sucesivamente... Este se puede trabajar usando una cola en donde vamos almacenando los nodos, los revisamos, añadimos sus hijos y lo sacamos. 

> - **Completitud:** Este sí es un algoritmo completo ya que explora todos los nodos de una determinada profundidad antes de pasar a la siguiente, es decir, primero explora a todos los hijos de la raíz y ya luego explora a todos los nietos y así sucesivamente. Adicionalmente, si el problema tiene solución, este la va a encontrar siempre, con que se cumpla la condición de que el factor de ramificación sea finito y que la memoria sea suficiente para guardar la frontera.
> - **Optimalidad:** Gracias a que este algoritmo encuentra la solución con el menor número de pasos posible, siempre que todas las acciones tengan el mismo costo, este va a encontrar la solución óptima. Si no hay costos uniformes, entonces no es óptimo.
> - **Complejidad en Memoria:** O(n!).
> - **Complejidad Temporal:** O(n!).

2. **A\* Search:**  Este combina las ventajas de la búsqueda codiciosa con la consideración del costo del camino.  
A diferencia del enfoque codicioso que solo mira la heurística, **A\*** utiliza una función de evaluación que suma: **f(n) = g(n) + h(n)**. Donde: **f(n)** es el valor de evaluación total del nodo; **g(n)** es el costo real del camino desde el nodo inicial hasta *n*; y **h(n)** es la estimación heurística del costo desde *n* hasta la meta.

> - **Completitud:** Sí es completo; siempre que exista una solución, la encontrará.  
> - **Optimalidad:** Depende de que la heurística cumpla:  
>> - **Admisibilidad:** h(n) ≤ h\*(n), donde h\*(n) es el costo real mínimo desde *n* hasta la meta.  
>> - **Consistencia:** Una heurística h(n) es consistente si para cada nodo *n* y cada sucesor *n'* generado por la acción *a*: h(n) ≤ c(n,a,n') + h(n'); donde c(n,a,n') es el costo de ir de *n* a *n'* mediante *a*.
> - **Complejidad en Memoria:** $O(b^d)$; siendo **b** el factor de ramificación y **d** la profundidad del árbol.
> - **Complejidad Temporal:** $O(b^d)$; siendo **b** el factor de ramificación y **d** la profundidad del árbol.


3. **Branch and Bound:** Este explora sistemáticamente el espacio de soluciones, pero descarta (poda) ramas completas si sabe que no pueden mejorar la mejor solución encontrada hasta el momento. En el 8-puzzle, se puede usar para buscar soluciones óptimas evitando expandir estados que ya son peores que una solución parcial conocida. Para usarlo es necesario tener una función de costos que guíe la exploración. Acá también aparece el concepto de la cota, que es el costo total de la mejor solución encontrada hasta ahora.

> - **Completitud:** Este será completo si se exploran todas las ramas cuyo costo sea menor a la cota (y se actualiza esta correctamente).
> - **Optimalidad:** Este será óptimo siempre que se use una función de costo exacta o una heurística admisible.
> - **Complejidad en Memoria:** O($n^2$).
> - **Complejidad Temporal:** O($n^2 * n!$).


### **Conclusión:** 
A partir de las descripciones dadas en este apartado, se podría intuir que el "peor" algoritmo de los tres dados sería el BFS ya que este explora todos los nodos en la profundidad actual, lo cual lo puede volver ineficiente al no priorizar caminos que sean prometedores. Por lo tanto, parecería que la decisión está entre A* y Branch and Bound, sin embargo, debido a que en este materia solo hemos visto el primero (A*), este será el que usaremos para resolver el problema. El A* es un algoritmo completo y óptimo (si usamos una heurística admisible); y tiene unas complejidades en memoria y tiempo que son bastante adecuadas.

***

## Paso 3: Definición del espacio de estados
Para simplificar el problema, consideramos que el **agente** es la **casilla vacía** (representada por 0) y que es **ella la que se mueve** en lugar de pensar que se mueven todas las fichas hacia el hueco.  

La casilla vacía solo puede desplazarse **un paso** por movimiento, en una de las cuatro direcciones posibles:
- **Arriba (ar)**
- **Abajo (ab)**
- **Izquierda (iz)**
- **Derecha (de)**

> Restricciones:
> - Si el hueco está en un borde, no podrá moverse hacia fuera del tablero (por ejemplo, si está en la columna más a la izquierda, no podrá moverse a la izquierda).
> - No se permiten movimientos en diagonal.

---

#### Espacio de estados
El **espacio de estados** es el conjunto de todas las configuraciones posibles del tablero que pueden alcanzarse desde algún estado inicial válido.  

En el 8-puzzle:
- El tablero tiene 9 posiciones (8 fichas y 1 hueco).
- Sin restricciones, hay \(9! = 362\,880\) permutaciones posibles.
- Debido a una propiedad de **paridad** (invariante de permutaciones), **solo la mitad** de estas configuraciones son alcanzables desde cualquier estado inicial.
- Por lo tanto, el tamaño real del espacio de estados es:

$|S| = (9!) / 2 = 181,440$ **estados alcanzables**


Cada **estado** se define por:
1. La posición del hueco (agente).
2. La disposición de las 8 fichas en el tablero.

---

#### Representación de estados
El tablero del 8-puzzle es una matriz de 3×3 con índices de fila \(i\) y columna \(j\) que van de 0 a 2.  

Ejemplo de indexación:
 
```plaintext
(0, 0)   (0, 1)   (0, 2)        (1)   (2)   (3)
(1, 0)   (1, 1)   (1, 2)   ==   (4)   (5)   (6)
(2, 0)   (2, 1)   (2, 2)        (7)   (8)   (9)
```

### Acciones:
De forma general, el agente puede moverse 1 casilla a la vez hacia arriba, abajo, a la derecha o a la izquierda. Sin embargo, la definición exhaustiva de las acciones disponibles en cada caso es:
* **Casilla 1:** casilla 2, casilla 4
* **Casilla 2:** casilla 1, casilla 5, casilla 3
* **Casilla 3:** casilla 2, casilla 6
* **Casilla 4:** casilla 1, casilla 7, casilla 5
* **Casilla 5:** casilla 2, casilla 4, casilla 6, casilla 8
* **Casilla 6:** casilla 3, casilla 5, casilla 9
* **Casilla 7:** casilla 4, casilla 8
* **Casilla 8:** casilla 7, casilla 5, casilla 9
* **Casilla 9:** casilla 8, casilla 6

### Función (Modelo) de Transición:
Definimos la función:

$F(e_a, a) = e_n$

Donde:
- $(F)$ es la función de transición.
- $(e_a)$ es el estado actual.
- $(a)$ es la acción (ar, ab, de, iz).
- $(e_n)$ es el nuevo estado resultante.

Ejemplos:
* F(1, de) = 2
* F(1, ab) = 4
* F(2, iz) = 1
* F(2, ab) = 5
* F(2, de) = 3
* F(3, iz) = 2
* F(3, ab) = 6
* F(4, ar) = 1
* F(4, ab) = 7
* F(4, de) = 5
* F(5, ar) = 2
* F(5, iz) = 4
* F(5, de) = 6
* F(5, ab) = 8
* F(6, ar) = 3
* F(6, iz) = 5
* F(6, ab) = 9
* F(7, ar) = 4
* F(7, de) = 8
* F(8, iz) = 7
* F(8, ar) = 5
* F(8, de) = 9
* F(9, iz) = 8
* F(9, ar) = 6

### Costo de las Acciones: 
Todas las acciones tienen el mismo costo:

$\text{Costo}(a) = 1$
***

## Paso 4: Diseño de la heurística
Como usaremos el algoritmo de A* Search, el cual es uno de búsqueda informada, para aplicarlo correctamente necesitaremos usar una heurística, y encontramos dos posibles: la heurística de las casillas mal acomodadas y la heurística de la distancia Manhattan. En este caso, consideramos que puede ser mejor usar la segunda, por lo que la definiremos a continuación.

**Heurística de la Distancia Manhattan:** Esta heurística calcula la suma de las distancias Manhattan (distancia en cuadrícula) entre la posición actual de cada ficha y su posición objetivo. La distancia Manhattan para una ficha es la diferencia absoluta entre su fila y columna actuales y su fila y columna objetivo. Su definición matemática para matrices (como es este caso) es la siguiente:

$h(n) = Σ_{i∈{1..8}} ( |x_i − x_i*| + |y_i − y_i*| )$
donde $(x_i, y_i)$ es la posición actual de la ficha $i$, $(x_i*, y_i*)$ es su posición objetivo, y no se incluye el espacio vacío.


La distancia Manhattan es, entonces, una heurística utilizada para determinar la distancia entre dos puntos en un camino con forma de cuadrícula. A diferencia de la distancia euclidiana, que mide la línea más corta posible entre dos puntos, la distancia Manhattan mide la suma de las diferencias absolutas entre las coordenadas de los puntos. Esta debe desplazarse siguiendo las líneas de la cuadrícula.

Para el problema del 8-puzzle, la heurística de la distancia Manhattan es admisible y consistente. Es **admisible** porque nunca sobreestima, porque mide el mínimo de movimientos si no hubiera bloqueos. Sabemos que h(n) = suma de las distancias Manhattan de cada ficha hasta su posición objetivo. Por lo que cada movimiento de una ficha solo puede acercarla o alejarla en 1 casilla en fila o columna. Por lo tanto, la distancia Manhattan de una ficha es el número mínimo de movimientos necesarios para colocarla en su lugar ignorando las demás fichas. Como la interacción con otras fichas nunca puede reducir el número de movimientos mínimos, sino mantenerlo o aumentarlo, h(n) ≤ costo real.

Y es **consistente** porque al mover una ficha, la diferencia de heurística es ≤ al costo del movimiento (1). Pasar de $n$ a $n'$ implica mover una ficha al espacio vacío. Ese movimiento cambia la distancia Manhattan de esa ficha en exactamente 1 unidad (la reduce en 1 si la mueve hacia su meta, la aumenta en 1 si la aleja). Todas las demás fichas mantienen su distancia. Por lo tanto: $h(n) - h(n') \leq 1 \quad\Rightarrow\quad h(n) \leq 1 + h(n')$

***

## Paso 5: Desarrollo del código

***

## Paso 6: Presentación de resultados

# Solución Problema 2 (GA): 

## Descripción del problema
El problema seleccionado tiene como objetivo construir un horario semanal que asigne bloques de tiempo las actividades que arbitrariamente seleccionaremos (clases obligatorias, estudio, gimnasio y ocio) con una disponibilidad en terminos de tiempo semanal que estableceremos entre las 06:00 y 22:00 desde el dia lunes a domingo para un total horario disponible de 112 horas (toda la semana de 6:00 am a 10 pm). Debo respetar restricciones como: restringir que el horario establecido para una actividad no se pueda ver compartido por el horario de otra actividad de ninguna forma, asistir a todas las clases en sus horas fijas, cumplir un mínimo de horas de estudio por materia, planear 3 sesiones de gimnasio a la semana en días no consecutivos y dejar al menos un bloque diario libre para descansos o imprevistos. Busco un horario balanceado y realista que maximice el cumplimiento de objetivos y preferencias.
Vamos a establecer la duracion de las actividades a partir de bloques equivalentes a 2 horas por lo que en otras palabras la disponibilidad total es de 56 Bloques semanales a repartir entre:
- 25 Clases de asistencia obligatoria semanales (1 clases equivale a un bloque)(50H).
- 5 Sesiones de gimnasio semanales (1 sesión de gimnsasio equivale a un bloque)(10H).
- 7 sesiones de estudio semanales (1 sesión de estudio equivale a un bloque)(14H).
- Sesiones de ocio limitadas a la disponibilidad horaria predispuesta anteriormente (Horas de ocio <= 74).

## Tipo de problema
Nuestro problema seleccionado es un problema de *programacion* debido a que se deben ordenar, organizar y optimizar una serie de bloques horarios en base a unos recursos limitados que en este caso son las horas semanales asignadas a cada actividad definida en la descripción del problema.

## Argumentación y Sustentación de efectividad 
### Por qué un GA es ideal para la solución de nuestro problema:
1. Espacio de Soluciones Complejo y Grande
Nuestro problema tiene un espacio de búsqueda enorme:
7 días × 8 bloques = 56 posiciones temporales
5 tipos de actividades diferentes
Posibles combinaciones: 5^56 = un número astronómicamente grande
Por lo que Métodos de busqueda exactos (como fuerza bruta) serían computacionalmente inviables.
en cambio nuesto GA Explora el espacio de manera inteligente, no exhaustiva.
2. nuestro problema es de asignación combinatoria:
Cada bloque debe tener exactamente una actividad
Las actividades tienen cantidades fijas que distribuir
El orden y la distribución importan
Los algoritmos genéticos son excelentes para problemas combinatorios porque pueden explorar diferentes combinaciones eficientemente,
los operadores de cruce y mutación generan nuevas combinaciones válidas y por ultimo la población mantiene diversidad de soluciones.
3. Optimización Multi-Objetivo
Nuestro problema busca optimizar multiples objetivos de forma simultanea, por lo que escoger un GA nos permite manejar estos objetivos a través de la funcion fitness que combina todos estos criterios.
4. Balance entre exploración y explotación:
Exploración: Probar diferentes distribuciones de actividades
Explotación: Refinar las mejores soluciones encontradas
¿Cómo lo logra el GA?
Mutación: Explora nuevas regiones del espacio de soluciones
Cruce: Combina características prometedoras de diferentes horarios
Selección: Se enfoca en las mejores soluciones
Elitismo: Preserva las mejores soluciones encontradas

## Representación de la solución y evaluación de calidad
Representación del cromosoma

El cromosoma es una lista de 56 genes, cada uno representa un bloque de 2 h en el rango 06:00–22:00 para los 7 días.

Cada gen toma uno de estos valores: CLASE, GYM, ESTUDIO, OCIO, LIBRE.

Las clases fijas ocupan posiciones inmutables del cromosoma.

<img width="737" height="116" alt="image" src="https://github.com/user-attachments/assets/8c93ed14-9b14-43e2-8f8a-b064ecfc20ce" />

### Representación del genoma 
<img width="702" height="65" alt="image" src="https://github.com/user-attachments/assets/d37af179-2d14-454b-b269-8d85bed3159b" />

### Mapeo de posiciones
<img width="773" height="332" alt="image" src="https://github.com/user-attachments/assets/952558b4-40dd-4ec8-a50e-82cffa877348" />

### Evaluación de calidad (fitness)

La función fitness devuelve un valor a maximizar: mayor fitness = mejor horario. Se compone de penalizaciones (restricciones) y recompensas (preferencias).

<img width="706" height="228" alt="image" src="https://github.com/user-attachments/assets/c9c48e4d-c5a0-4151-8956-95f769807bb9" />

Penalizaciones duras (Penalizaciones altas)

1. Respetar clases fijas

<img width="611" height="115" alt="image" src="https://github.com/user-attachments/assets/74e31dc0-0ee5-4d5b-a5ac-ee6fdf09dc6d" />

2. Conteos exactos de actividades

<img width="708" height="143" alt="image" src="https://github.com/user-attachments/assets/c807f6db-c720-4aaa-8aab-29a7c7d81fce" />

3. Al Menos 1 LIBRE por Día

<img width="682" height="129" alt="image" src="https://github.com/user-attachments/assets/d46cec7b-74ff-4d9d-859c-68da8a4a4298" />

Penalizaciones blandas / Recompensas mayores

1. Evitar GYM en días consecutivos

<img width="717" height="291" alt="image" src="https://github.com/user-attachments/assets/541de87b-9c1e-4152-992f-509ef520da46" />

2) Recompensar ESTUDIO contiguo

<img width="684" height="165" alt="image" src="https://github.com/user-attachments/assets/32b9a301-1160-4a14-a86a-326de37ef03b" />


3) Penalizar “islas” LIBRE entre actividades

<img width="676" height="295" alt="image" src="https://github.com/user-attachments/assets/18601171-58e8-437a-b0f4-bbf165b83b80" />

4) Recompensar OCIO en fin de semana

<img width="824" height="179" alt="image" src="https://github.com/user-attachments/assets/45a2674c-22de-4603-8d57-2cf4ddd9bd62" />

Calculo Final de fitness 

<img width="576" height="38" alt="image" src="https://github.com/user-attachments/assets/41051089-f140-4ba0-84c1-db966e3b4892" />

## Descripcion de los elementos de nuestro GA
### 1. Selección 

<img width="482" height="111" alt="image" src="https://github.com/user-attachments/assets/a426d82f-f099-41d2-88a0-02f5c35cf037" />

Como Funciona:
1. Selecciona 3 individuos aleatorios de la población
2. Evalúa el fitness de cada uno
3. Retorna el mejor de los 3
Ejemplo:

<img width="603" height="283" alt="image" src="https://github.com/user-attachments/assets/835c57d4-bae9-41a7-8ff6-0979e6089d6e" />

### 2. Cruce

<img width="736" height="228" alt="image" src="https://github.com/user-attachments/assets/5834e9d7-671e-421e-9cd4-dfb742440c30" />


Como Funciona:
1. Probabilidad de cruce: 80% de probabilidad de realizar cruce
2. Selecciona 2 puntos aleatorios en el genoma
3. Combina segmentos de ambos padres
4. Repara el hijo para mantener factibilidad

Ejemplo:

<img width="782" height="151" alt="image" src="https://github.com/user-attachments/assets/89222bc0-444d-4288-b694-ed0c3514cc97" />

### 3. Mutación

<img width="812" height="517" alt="image" src="https://github.com/user-attachments/assets/14371241-d728-4953-9d79-ac918862608d" />


#### Tipos de Mutación
1. Swap (Intercambio)
- Selecciona un día aleatorio
- Intercambia 2 bloques dentro del mismo día Respetando clases fijas
2. Reasignación
- Selecciona una posición aleatoria
- Cambia la actividad por una nueva
- Respetando clases fijas

Ejemplo: 

<img width="821" height="343" alt="image" src="https://github.com/user-attachments/assets/3994e68d-7dbd-41ef-9dff-b576c7f7ea19" />

### 4. Criterio de Parada


<img width="773" height="268" alt="image" src="https://github.com/user-attachments/assets/34f74f74-118b-458c-8be6-4e55619d2417" />


Criterios de Parada Implementados
1. Generaciones Fijas
- 200 generaciones como límite principal
- Balance tiempo/calidad: Suficiente para convergencia
2. Monitoreo de Progreso


<img width="699" height="62" alt="image" src="https://github.com/user-attachments/assets/09c8cef4-eb38-427d-9078-0126b63bfa01" />


# Análisis Final y Conclusiones

## Problema 1: 8-puzzle con algoritmos de búsqueda
En el primer problema exploramos un **agente de búsqueda** aplicado al clásico rompecabezas 8-puzzle.  
El análisis de algoritmos (BFS, A* y Branch and Bound) nos permitió concluir que:

- **BFS** es completo y óptimo cuando el costo es uniforme, pero se vuelve ineficiente en memoria y tiempo conforme aumenta la profundidad de la solución.  
- **Branch and Bound** es más eficiente que BFS gracias a la poda, y puede garantizar soluciones óptimas, aunque su rendimiento depende del orden en que se exploren los nodos.  
- **A\*** resultó el más adecuado en este contexto, ya que, al usar una heurística admisible (distancia Manhattan), ofrece completitud y optimalidad con un balance razonable entre tiempo y memoria.  

La implementación práctica demostró que A\* es capaz de resolver configuraciones complejas en pocos milisegundos y con un número limitado de nodos explorados (736 en el ejemplo). Esto confirma la importancia de contar con **buenas heurísticas** para guiar la búsqueda en problemas combinatorios.

---

## Problema 2: Generación de horarios con Algoritmo Genético
El segundo problema abordó la **planificación de horarios semanales**, un caso de asignación combinatoria con restricciones duras y blandas.  
En este caso, los **algoritmos genéticos (GA)** fueron una opción ideal porque:

- El espacio de búsqueda es gigantesco (5^56 combinaciones posibles), lo que hace inviable un método exacto.  
- El GA logra un **balance entre exploración y explotación** gracias a operadores como selección, cruce, mutación y elitismo.  
- La representación mediante cromosomas permitió modelar fácilmente actividades fijas (clases) y variables (ocio, estudio, gimnasio).  
- La función de fitness combinó penalizaciones y recompensas para cumplir restricciones (asistencia obligatoria, horas mínimas de estudio, sesiones de gimnasio no consecutivas) y preferencias (ocio en fines de semana, estudio contiguo).  

Con esto, el GA mostró ser una técnica flexible y robusta para problemas de planificación donde se buscan **soluciones satisfactorias y realistas** más que soluciones exactas.

---

## Conclusiones Generales
- Ambos problemas muestran cómo los **agentes de IA** pueden modelarse a partir de la **formulación del espacio de estados** y el uso de **estrategias de búsqueda u optimización**.  
- El **8-puzzle** ejemplifica problemas de búsqueda en espacios discretos y finitos, donde la calidad de la heurística es clave para el rendimiento.  
- El **problema de horarios** representa un escenario realista de **optimización combinatoria**, donde los métodos exactos son impracticables y los **algoritmos evolutivos** ofrecen soluciones viables.  
- En conjunto, estos ejercicios refuerzan la idea de que **no existe un único algoritmo universalmente mejor**, sino que la **naturaleza del problema** debe guiar la selección del enfoque (búsqueda exacta, heurística o metaheurística).  

En resumen, el trabajo permitió aplicar de forma práctica conceptos de búsqueda y optimización vistos en clase, comprobando cómo la teoría se traduce en agentes capaces de resolver problemas complejos del mundo real.