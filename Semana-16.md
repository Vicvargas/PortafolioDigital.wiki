**Martes 05/11/19**

## **Actividad**

Continuamos con el taller de bases de datos.

**Script para insertar datos en MySQL:**

INSERT INTO < tablename >

(campo1, campo3, campo4, campo1, campo6)

VALUES

(' ', ' ', ' ', ' ', ' ',),

(' ', ' ', ' ', ' ', ' ')

Si el tipo de dato es otro aparte de varchar entonces no se ponen las comillas.

**Para eliminar:**

DELETE FROM < tablename >

WHERE nombrecolumna = 'data'


**Para actualizar:**

UPDATE < tablename >

Set < campo1 > = ' '

WHERE id = < valor >

**Para consultar: **

SELECT * FROM < tablename >

SELECT * FROM < tablename > WHERE columna = ' ' 

SELECT campo1, campo2 FROM < tablename > WHERE columna = ' '

SELECT * FROM Estudiante 
SELECT * FROM Curso1 WHERE idCurso = 'MA1102'
SELECT nombre, edad FROM Estudiante WHERE carnet = 2017080238

SELECT *

FROM Estudiante E  // Ahora la tabla estudiante la llamamos como E

WHERE E.nombre LIKE '%A' // Los que terminan en A


SELECT E.carnet, N.idCurso, N.nota 

FROM Estudiante E

INNER JOIN Notes N ON E.carnet = N.carnet

WHERE E.carnet IN (2017097147, 2017080238)


## **Segunda actividad de la bitácora**

Nos hicimos en grupos de 3 y se nos asignaron conceptos asociados a un tema y debíamos hacer un agrupamiento lógico de estos conceptos, después de que el profesor revisara que estaban bien hicimos un mapa conceptual con estos conceptos y sus relaciones. 

![](https://i.imgur.com/hLr4pNf.png)


**Jueves 07/11/19**

Este fue el último día de clases.

Realizamos el quiz 10. También comimos pizza e hicimos un mini libro donde escribimos retroalimentación acerca del curso y del profesor.