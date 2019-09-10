**06/08/19**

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
