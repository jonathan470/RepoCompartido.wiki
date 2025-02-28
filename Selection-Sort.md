Metodo de seleccion Gersson Valencia

El algoritmo de ordenamiento por selección es un método fácil y entendible pero ineficiente para ordenar listas. Funciona seleccionando el elemento más pequeño de la parte no ordenada del arreglo y colocándolo en la posición correcta, repitiendo este proceso hasta que la lista esté completamente ordenada.

Complejidad temporal (Big O):
Peor caso: O(N²) Ocurre cuando los nombres están en orden inverso (de la Z a la A).
El algoritmo sigue buscando el mínimo en cada iteración, haciendo el máximo número de comparaciones.
Caso promedio: O(N²) La lista está desordenada aleatoriamente.
Aún así, el algoritmo siempre compara cada elemento restante, así que el número de comparaciones sigue siendo cuadrático.
Mejor caso: O(N²) Incluso si la lista ya está ordenada alfabéticamente (de la A a la Z), el algoritmo recorre todas las posiciones y verifica cada nombre.
Aunque no haga intercambios, las comparaciones siguen ocurriendo.


Independientemente del orden inicial de los elementos, el algoritmo siempre recorre todas las posiciones para buscar el mínimo, lo que lo convierte en un método cuadrático.

Ventajas: Es fácil de entender e implementar.
Desventajas: No es eficiente para listas grandes debido a su complejidad cuadrática.