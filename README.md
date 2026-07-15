# Algoritmos de Búsqueda

Implementación y ejemplos de algoritmos de búsqueda no informada sobre grafos ponderados, desarrollado como parte del curso de Introducción a la Inteligencia Artificial.

## Algoritmos incluidos

- **DFS** (Búsqueda en Profundidad) — explora usando una pila (stack). No garantiza el camino más corto ni el de menor costo.
- **BFS** (Búsqueda en Anchura) — explora usando una cola (queue). Garantiza el camino con menos aristas (saltos), no el de menor costo.
- **UCS** (Búsqueda de Costo Uniforme) — explora usando una cola de prioridad según el costo acumulado. Garantiza el camino de menor costo total.
- **Minimax** — algoritmo de búsqueda adversarial para juegos de dos jugadores de suma cero (ej. Tic-Tac-Toe, Ajedrez). Un jugador maximiza el valor del estado (MAX) y el otro lo minimiza (MIN), explorando el árbol de juego de forma recursiva hasta los estados terminales o una profundidad límite.

## Contenido del repositorio

```
.
├── README.md
├── grafo1.png          # Grafo utilizado en los ejercicios de búsqueda no informada
├── ejercicio1.md        # Solución con DFS, BFS y UCS (nodos explorados, frontera, ruta y árbol de búsqueda)
└── minimax.md            # Solución con Minimax (árbol de juego, valores y jugada óptima)
```

## Cómo leer las soluciones

Para DFS, BFS y UCS se muestra:

1. **Nodos explorados** en orden de exploración.
2. **Evolución de la frontera** (pila / cola / cola de prioridad) en cada paso.
3. **Ruta final** obtenida, con su costo total.
4. **Árbol de búsqueda** generado.

Para Minimax se muestra:

1. **Árbol de juego** completo, con los valores de utilidad en los nodos hoja.
2. **Valores propagados** en cada nivel (MAX / MIN).
3. **Jugada óptima** resultante para el jugador MAX.

## Convención utilizada

- Los vecinos de cada nodo se expanden en **orden numérico ascendente**.
- Se usa *graph-search*: un nodo no se vuelve a agregar a la frontera si ya fue explorado o ya está en ella.
- En UCS, si hay empate en el costo acumulado, se desempata por el número de nodo más pequeño.

## Autor

Abel — Instituto Tecnológico de las Américas (ITLA)
