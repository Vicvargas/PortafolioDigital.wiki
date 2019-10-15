**15/10/19**

**RAID 10**

* Referido como RAID 1+0.
* Mirroring and stripping. 
* Requeridos mínimo 4 discos.
* Data is written in stripes across primary disks.
* Excelente redundancia y rendimiento.
* Es la mejor opción cuando tenemos aplicaciones críticas.
* Es bastante complejo de implementar.
* Los discos primarios son mirrored a los discos secundarios. 


Finalizamos el tema de RAID.

**File Systems**

Vamos a hablar de almacenamiento desde una perspectiva diferente. Veníamos hablando de discos y sus operaciones (leer y escribir en los bloques). Pero, si solo usáramos estas operaciones, ¿cómo sabríamos donde está toda la información? ¿Còmo evitar que un usuario accese a la información de otro usuario? ¿Cómo sabríamos cuáles bloques están disponibles?


Un file system es una representación o una abstracción de la información almacenada en el disco duro; es una parte del sistema operativo que permite interactuar con los archivos. Nos la da el sistema operativo. Son unidades lógicas de información creadas por procesos y son independientes. La información contenida en los archivos es persistente: No se ve afectada por creación de procesos o terminación de procesos (la información se mantiene). 

Tipos de file systems:

* Ext2, Ext3 (Linux)
* NTFS (Windows)
* FAT, FAT32 (Windows)
* COFS (CD ROM)
* Many others

**Requerimientos para implementar un sistema de archivos:**

Persistencia
Velocidad
Tamaño: Mayor capacidad de almacenamiento o gestionarlo de forma eficiente.
Sharing: Brindar opción de compartir información de mis archivos con otros usuarios.
Protección: Dejar que otras personas vean o editen mis archivos.
Fácil de usar: Garantizar que brinde un acceso sencillo.
Acceso random: Poder acceder a cualquier parte del sistema de archivos sin recorrer todo lo que tiene el disco duro.

**Conceptos:**

* Disco: Permanent storage.
* Bloque: Smallest writable unit by a disk or FS.
* Partición: Subset of blocks.




