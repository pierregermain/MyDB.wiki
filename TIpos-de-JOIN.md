- [OUTER JOIN vs. INNER JOIN](#outer-join-vs-inner-join)
	- [LEFT OUTER JOIN (o LEFT JOIN)](#left-outer-join-o-left-join)
	- [RIGHT OUTER JOIN](#right-outer-join)
- [INNER JOIN](#inner-join)
- [FULL OUTER JOIN](#full-outer-join)
- [Otros tipos de JOIN](#otros-tipos-de-join)


# OUTER JOIN vs. INNER JOIN

- Resultado nos da una tabla
  (Une dos tablas, a la izquierda la tabla que llamaremos LEFT, a la derecha la tabla RIGHT)
- Dependiendo del resultado que queramos hacemos uno u otro tipo
- Se juntan las tablas según un ID que viene especificado con el *ON*
- No hace falta especificar OUTER

### LEFT OUTER JOIN (o LEFT JOIN)

 - Mantiene siempre los ID's de la "LEFT" Table
 - Por lo tanto pueden aparecer NULLS en la tabla derecha RIGHT

```
SELECT left_table.*
  FROM left_table 
  LEFT JOIN right_table ON left_table.id = right_table.id
  WHERE right_table.id IS NULL;
```

### RIGHT OUTER JOIN

  - Mantiene siempre los ID's de la "Right" Table
  - Por lo tanto pueden aparecer NULLS en la tabla izquierda LEFT.

# INNER JOIN

- Solo devuelve los datos que concuerdan con la query. 
- NO devuelve NULLS. 
- Es la tipica SELECT * FROM tabla WHERE condicion

# FULL OUTER JOIN

- Es unir un Left Join y un Right Join (es decir pueden aparecer nulls a ambos lados)

# Otros tipos de JOIN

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


