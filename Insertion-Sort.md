El metodo de Insertio Sort - Jhonatan David Valencia Silva

El algoritmo que implemente en el método de Insertion Sort, tiene como eficiencia en algoritmos Big O lo siguiente:
El algoritmo Insertion Sort es un método simple y efectivo para ordenar listas pequeñas o casi ordenadas. En mi implementación, he aplicado este algoritmo para ordenar una lista de diccionarios basada en la clave "name".

- En el mejor caso, cuando la lista ya está ordenada, el número de comparaciones y movimientos es mínimo, resultando en O(N).
- En el peor caso, cuando la lista está en orden inverso, cada elemento debe moverse a su posición correcta, lo que genera una complejidad de O(N²).
- En un caso promedio, el algoritmo también tiene una eficiencia de O(N²), lo que lo hace poco adecuado para listas grandes.
Es recomendable aplicar este método si la lista es pequeña (ó sea tiene menos de 20-30 elementos). Además si la lista está casi ordenada, ya que se acerca a O(N) y también cuando se necesita un algoritmo simple y sin consumo extra de memoria.

En conclusión, Insertion Sort no es el algoritmo más eficiente para grandes volúmenes de datos, pero es una excelente opción para situaciones específicas donde la simplicidad y el ordenamiento incremental sean preferidos.
