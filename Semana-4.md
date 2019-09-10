**Martes 20/08/19**

**Contenidos**

Punteros: Arrays y aritmética

Declarar un array como int vec [5] es asignar un contiguo bloque de memoria. La variable vec es un puntero al primer elemento del array.

Referencias
Significa casi lo mismo que un puntero, aunque es más usado en el contexto de pasar parámetros. Puntero se usa más en C++ y referencia en otros lenguajes. C++ soporta el tipo de dato referencia.

Pasar parámetros en C++

Existe paso de parámetros por valor y por referencia.

Por valor: El caller no va a ver los cambios hechos por el callee a los parámetros pasados. El callee recibe una copia independiente del parámetro.

Por referencia: Pasar un parámetro por referencia es recibir un puntero a un parámetro.
El caller ve los cambios hechos por el callee.

En C++ existen new y delete que son equivalentes a malloc en C++.

Garbage collector: Hace un mapeo de todas las referencias en el heap.
Tiene dos fases:
Fase de marcado: Identifica las fases del heap que están siendo utilizadas y las que no.
Fase de reclamación: Todas las celdas de memoria las retorna al memory pool.

