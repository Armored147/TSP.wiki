## Planteamiento
![image](https://github.com/Armored147/TSP/assets/88865356/523fe731-b5e3-41f4-ac15-5f3ac036b753)
Para este proyecto dividimos las opciones entre:
* Algoritmos exactos
* Algoritmos heurísticos de construcción
* Algoritmos heurísticos de mejora
* Otros algoritmos
## Soluciones
Los algoritmos exactos emplean modelos matemáticos, mientras que los algoritmos aproximados encuentran soluciones utilizando heurísticas, metaheurísticas y mejoras iterativas.

## Aloritmos exactos
* ### Ramificación y Poda(Branch and Bound)

El algoritmo de ramificación y poda (Branch and Bound) aplicado al Problema del Viajante (TSP) busca la ruta más corta que visita cada ciudad exactamente una vez y regresa a la ciudad de origen. Comienza descomponiendo el problema en subproblemas más pequeños, representados como nodos en un árbol de búsqueda. Cada nodo refleja una ruta parcial que se expande generando nuevos subproblemas al visitar nuevas ciudades. Para cada nodo, se calcula un límite inferior del coste total de completar el tour, utilizando técnicas como el árbol de expansión mínima (MST) para estimar el coste adicional. Los nodos cuyo límite inferior supera el coste de la mejor solución conocida (solución incumbente) se podan del árbol, ya que no pueden llevar a una solución mejor. El árbol se explora sistemáticamente, preferiblemente usando una búsqueda en profundidad, y cada vez que se encuentra un tour completo, se compara su coste con el de la solución incumbente, actualizándola si es más corto. Este proceso continúa hasta que se han evaluado todas las posibles rutas o se han podado todas las ramas no prometedoras, resultando en la ruta óptima para el TSP.


