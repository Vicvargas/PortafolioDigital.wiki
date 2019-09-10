**Martes 06/08/19**

**Contenidos**

Memory Management: Program level

Cuando un programa está en ejecución se llama proceso. La forma en que está cargado en memoria varía según el lenguaje en el que estamos trabajando.

Memory Layout en C++

![](https://1.bp.blogspot.com/--DbHJVG9YY8/XKBBfzMrwQI/AAAAAAAAAkY/b7AC1v1RZao5t5zqm7enpBuzbHcpTcuIACLcBGAs/s1600/memory%2B3.png)

Stack
Sección del memory layout. Se comporta de forma LIFO.
Está compuesta por un set de stack frames y cada uno de estos es una llamada a una función. Cuando llamamos a una función, se crea un nuevo stack frame y se inserta al stack; cuando se hace un return, se quita un stack frame.

Cada stack frame contiene al menos uno de estos:
* Variables dentro del método o función a llamar (variables automáticas).
* Línea de la función llamando (dónde hacer el return).
* Parámetros de la función que estoy llamando.
* El stack gestiona la memoria por usted. Es transparente.
* Cuando un stack frame sale del stack, todo el almacenamiento se libera automáticamente.
* Hay un límite conocido en el tamaño de las variables.

**El scope de las variables puede ayudar a entender cómo funciona el stack.**

Heap 

Sección de un proceso de memory layout. No se gestiona automáticamente, hay que tener cuidado.
Tenemos que interactuar directamente con el heap:
Allocate memory (asignar)
Deallocate/ free memory
Resize memory 

¿Cómo interactuar con el heap?
C provee un API:
* malloc ↘

            Asignan espacio

        
* calloc ↗

* realloc → Reasigna o edita espacio

* free → Libera espacio

![](https://support.novell.com/techcenter/articles/img/ana1997030103.gif)
_Memory leak example_

¿Cuándo crear variables en el heap y cuándo en el stack?
Usar heap cuando:
Necesito asignar largos bloques de memoria.
Usar la variable mucho tiempo.
Crear una estructura que crece dinámicamente.

Usar stack cuando:
Necesito guardar variables pequeñas.
No necesito que se ejecuten fuera de un método.
La variable no crece dinámicamente.

Ventajas y desventajes del Heap y Stack 

Heap
✔ El programador controla cuando asigna memoria
✔ El tamaño de la asignación de memoria es controlable

✘ Más trabajo porque el programador gestiona la memoria
✘ El programador puede provocar errores

Stack 
✔ Las variables dependen de la ejecución del método
✔ Eficiente en tiempo y espacio
✔ Evita daños colaterales

✘ Short lifetime: Solo existe en el scope del método
✘ No se puede comunicar entre quien hace el llamado y el método donde se crean las variables


Punteros ☠ 

Hay muchas cosas que solo se pueden hacer con punteros. Cuando una variable se crea, se le asigna memoria a ésta. El puntero no almacena el valor de la variable, sino que solo la apunta. Almacena una referencia a otro valor, o sea, almacena la dirección de memoria de un valor en memoria.

**Cualquier puntero toma el mismo espacio: un entero.**

¿Cuántos bytes necesito para almacenar un puntero? 
Depende del lenguaje: 1 byte, 2 bytes, 4 bytes... Los que equivalgan a un entero en lenguaje. 



**Jueves 13/08/19**

¿Cuál es el punto de especificar un tipo al puntero?
Da una pista para saver el tipo de la variable a la que apunta. Ayuda a chequear errores y para saber cuántos bytes hay que leer.

Normalmente usamos punteros para lidiar con variables en el heap, pero también se pueden usar en el stack.

**Se usa el operador & para asignarle valor a un puntero.**

Para obtener el valor al que apunta el puntero es *. Cuando inicializo un puntero se le asigna un "bad value", o sea, una random adress. 

**RECORDAR SIEMPRE INICIALIZAR LOS PUNTEROS **

Un puntero puede apuntar a NULL, o sea, dirección de memoria 0. Desreferenciar un puntero a NULL causa un runtime error.

Operador * 

Devuelve el valor al que apunta el puntero. Lo que hace es desreferenciar un puntero.

Sharing

Es tener más de un puntero apuntando hacia la misma data. 

Shallow copy

Hacer una copia de la referencia, no de la data.

Deep copy

Hace una copia de la data. Se usan las instrucciones memcpy o strcpy.

