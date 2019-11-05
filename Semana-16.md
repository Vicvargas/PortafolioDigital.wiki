**05/11/19**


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
