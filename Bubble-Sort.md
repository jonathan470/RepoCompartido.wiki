Método burbuja Jonathan Rosas

El algoritmo que se implementó es Bubble Sort, que tiene la siguiente eficiencia en términos de Big O:

Complejidad:
Peor Caso (Array desordenado) = O(n²)
Caso Promedio (Mezcla de ordenado y desordenado) = O(n²)
Mejor Caso (Array ya ordenado) = O(n)

Analizando la implementación de nuestro algoritmo que se implementó:

Bucle externo: Corre desde i = 0 hasta i < N - 1, donde N es el tamaño de la lista. Esto significa que realiza N-1 iteraciones.
Bucle interno: Corre desde j = 0 hasta j < N - i - 1. En el peor de los casos, este bucle se ejecuta N-1 veces en la primera iteración, N-2 veces en la segunda, y así sucesivamente hasta la última iteración.

Ventajas:
Simplicidad: Fácil de entender e implementar.
Mejor caso: Si la lista ya está ordenada, el algoritmo puede reconocer esto rápidamente y detenerse.
Desventajas:
Ineficiencia: Para listas grandes, su rendimiento no es adecuado debido a su complejidad cuadrática en el peor y promedio de los casos.





