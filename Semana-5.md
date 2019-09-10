**Martes 03/09/19 **

**Actividad**

Al inicio de la clase el profesor se encargó de leer y explicar las especificaciones del proyecto y de evacuar dudas o preguntas que tuviéramos acerca de éste.


**Contenidos**

¿Qué es tiempo?
Tiempo de CPU; cuántas instrucciones ejecuto en x segundos.

Velocidad de reloj

Frecuencia a la que corre el CPU (Hz).

CPU Performance

Ciclos por instrucción
Instrucción por ciclo/segundo
Instrucciones elementales vs instrucciones compuestas


Instrucciones elementales

Siempre toman el mismo tiempo y éste no depende del tamaño del input.

No interesa cuántos ciclos de reloj la instrucción necesita para ser ejecutada.

T es una variable que denota el tiempo requerido para ejecutar la instrucción. Depende de la arquitectur y el hardware.

Instrucciones de tiempo constante

Aritméticas (+,-,/,%,^)
Operaciones de corrimiento (Bitwise) (<<,>>)
Logical operators (==, !=, and, or, ~)
Jumps(return values, method, calls)
Asignación de una variable o acceso a estructura indexada

Time Complexity Example 

boolean search(int arr[], int n){
boolean flag = false; //una declaración más una asignación = 2T

for(int i = 0; i<n, i++,){ //una declaración más asignación = 2T

                          //una comparación = 1T

                         //un incremento = 1T

  if(arr[i] == num){ //una comparación = 1T 
                    //acceso a una estructura indexada = 1T


break; //un jump = 1T
}

} }

En el if, se saca la complejidad de la condición y del else, la que sea mayor se la sumo al if.
Total time: 2T + N(StatementsT + T) + (N-1) T

