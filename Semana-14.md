**Martes 22/10/2019**

No hubo lecciones.

**Jueves 24/10/19**


# **Actividad**

Realizamos los quices 8 y 9. También realizamos las exposiciones de los algoritmos de compresión.

**LZZ8**

Fue la base para el algoritmo LZW.

Se logra la compresiòn al reemplazar las ocurrencias repetidas de datos con referencias a un diccionario que se basa en el flujo de datos de entrada.

Funcionalidad:


 1  1 A   A
 2  2 B   B
 3  3 C   C
 4  4 D   D
 1  5 A   AB
 3  6 C   CA
 4  7 B   BC
 4 8 D D
 5 9 A ABC
 9 10 A ABCE


**LZW**

Es sin pèrdida desarrollado por Terry Welch. La clave es crear sobre la marcha y de forma automàtica un diccionario de canedas que se encuentran dentro del archivo a comprimir. 

Utilizado en el programa Compress. Procesamiento de imàgenes GIF. En textos largos comprme hasta la mitad. 



