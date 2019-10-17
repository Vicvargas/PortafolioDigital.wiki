**Martes 08/10/19**



**Jueves 10/10/19**


**Raid 1** 

Tiene mirroring y tiene redundancia.

**RAID 2**

* No se usa normalmente. 
* Tiene stripping a nivel de bit.
* Todos los discos deben rotar de forma sincronizada. 
* Se ingresa el bit de paridad en un disco exclusivo.

**RAID 3**

Stripping a nivel de byte.
Tiene discos específicos para la paridad.
Todos los discos rotan de forma sincronizada.

**RAID 4** 

* Tiene strippping a nivel de bloque.
* Equivalente a un RAID 5 a diferencia de que toda la data de paridad está almacenada en un solo disco.
* Los archivos están distribuidos entre todos los dispositivos.
* Cada disco trabja de forma independiente. 
* Operaciones input/ output se ejecutan de forma paralela.

**RAID 5**

* Stripping a nivel de bloque.
* Paridad distribuida.
* Provee tolerancia a errores aunque dos discos fallen.
* Distribuye paridad y datos entre todos los discos.
* Requiere al menos dos discos. Lo ideal es que sean tres.
* Tiene un buen rendimiento y buena redundancia.
* Permite rápidas lecturas pero lentas escrituras.
* A nivel lógico podemos decir que tenemos un solo disco de paridad.
* El total del espacio disponible es ((número de discos -1) * size of smallest drive).
* Entre más drives usemos, más eficiente será el array de discos.
* Redundante significa que es capaz de reponerse ante un fallo de disco, pero voy a tener que estar reconstruyendo la información para poderla mostrar.
* Uses XOR to rebuild data and creates the parity strings. (O exclusivo)
* Se le aplica XOR a los discos que quedan vivos.


**RAID 6** 

* Stripping a nivel de bloque.
* Doble distribución de paridad.
* Fault tolerance up to failed disks.




