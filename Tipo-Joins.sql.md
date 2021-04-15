A continuación Tipo de Joins

# 1.1 OUTER JOIN vs. INNER JOIN

- Resultado nos da una tabla
  (Une dos tablas, a la izquierda la tabla que llamaremos LEFT, a la derecha la tabla RIGHT)
- Dependiendo del resultado que queramos hacemos uno u otro tipo
- Se juntan las tablas según un ID que viene especificado en con el ON
- No hace falta especificar OUTER

## A) Left Outer Join (or Left Join)

 - Mantiene siempre los ID's de la "LEFT" Table
 - Por lo tanto pueden aparecer NULLS en la tabla derecha RIGHT

```
SELECT left_tbl.*
  FROM left_tbl 
  "LEFT JOIN" right_tbl ON left_tbl.id = right_tbl.id
  WHERE right_tbl.id IS NULL;
```

## B) Right Outer Join

  - Mantiene siempre los ID's de la "Right" Table
  - Por lo tanto pueden aparecer NULLS en la tabla izquierda LEFT.

# 1.2. INNER JOIN

- Solo devuelve los datos que concuerdan con la query. 
- NO devuelve NULLS. 
- Es la tipica SELECT * FROM tabla WHERE condicion

# 1.3 FULL Outer Join

- Es unir un Left Join y un Right Join (es decir pueden aparecer nulls a ambos lados)

# 1.4 OTROS TIPOS DE JOIN

- Cross Join
Hace la combinación de todos los valores posibles de ambas tablas

- Equi-Join
Es hacer un Join normal con el signo "="

- Theta Join
Es como el Equi-Join pero usando otros operandos como "<"

- Natural Join
Mira automaticamente si columnas tienen el mismo nombre, y de allí hace un Join normal de igualdad. Son peligrosos de usar ya que si añadimos columnas con mismo nombre pueden dar resultados que no queremos.

- Self Join
Hace la combinación de la misma tabla consigo mismo. Sirve para ver por ejemplo si ha dos empleados del mismo pais origen.


