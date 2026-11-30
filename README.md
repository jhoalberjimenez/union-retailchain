# RetailChain — Consolidación de Inventario con UNION y UNION ALL

Práctica de SQL enfocada en combinar inventarios de múltiples sucursales (`inventario_sucursal_norte` y `inventario_sucursal_sur`) utilizando `UNION` y `UNION ALL` para distintos objetivos de negocio (catálogo único vs. auditoría de stock total).

## Estructura del repositorio

* `schema.sql`: Definición de tablas de inventario por sucursal e inserción de datos de prueba.
* `soluciones.sql`: Consultas con `UNION`, `UNION ALL` y comparación de conteo de filas (`COUNT(*)`).
* `README.md`: Análisis técnico y respuestas a las preguntas de la práctica.

---

## Preguntas de análisis

### 1. ¿Cuántas filas devuelve cada consulta y por qué son distintas? Explicá con ejemplos concretos de los datos qué filas se eliminaron con UNION.
* La consulta con **`UNION`** devuelve **11 filas** (catálogo único de productos).
* La consulta con **`UNION ALL`** devuelve **14 filas** (totalidad de registros de stock entre Norte y Sur: 7 de cada sucursal).

La diferencia de **3 filas** se debe a que `UNION` elimina las filas duplicadas en todas las columnas seleccionadas (`id_producto`, `nombre_producto`, `categoria`). En este dataset, las filas que aparecen en ambas sucursales y son eliminadas como duplicados por `UNION` corresponden a:
* `103` — `Monitor 4K 27"` (`Computación`)
* `104` — `Teclado Mecánico` (`Accesorios`)
* `106` — `SSD Externo 1TB` (`Almacenamiento`)

En cambio, el producto `Webcam HD 1080p` aparece dos veces en `UNION` (`107` en Sucursal Norte y `111` en Sucursal Sur) porque tiene distinto `id_producto`, por lo que las filas no son idénticas.

### 2. ¿Por qué UNION ALL es más eficiente que UNION? ¿Qué operación adicional realiza UNION internamente que consume más recursos?
`UNION ALL` es más eficiente porque simplemente **concatena** los conjuntos de resultados de cada `SELECT` sin verificar si hay filas repetidas.

`UNION` (sin `ALL`), en cambio, realiza internamente una operación adicional de **detección y eliminación de duplicados** (normalmente mediante ordenamiento `Sort` o tablas hash `Hash Match Aggregate` sobre todas las columnas proyectadas), lo que consume más CPU, memoria y tiempo de ejecución, especialmente en volúmenes grandes de datos.

### 3. ¿En qué casos de negocio usarías cada uno? Dá al menos dos ejemplos reales distintos a los del ejercicio.
* **Cuándo usar `UNION` (sin duplicados):**
  1. Unificar un **padrón de clientes o proveedores** provenientes de dos sistemas regionales para obtener una lista limpia de entidades únicas sin repetir personas o empresas.
  2. Consolidar un **catálogo de códigos de cuenta o rubros** de dos unidades de negocio para armar un listado maestro único de categorías.

* **Cuándo usar `UNION ALL` (con todos los registros):**
  1. Consolidar **movimientos o transacciones mensuales/anuales** guardados en tablas separadas (por ejemplo, `ventas_2025` y `ventas_2026`) para calcular facturación total o cantidad de operaciones sin perder ningún registro.
  2. Reunir **logs o registros de eventos** de distintos servidores para analizar volumen total de actividad o auditoría cronológica completa.

### 4. ¿Qué pasa si las columnas de ambas consultas no coinciden en número o tipo? ¿Qué error genera SQL?
* **Si no coinciden en número de columnas:** SQL devuelve un error de sintaxis/semántica (en SQL Server: *"All queries combined using a UNION, INTERSECT or EXCEPT operator must have an equal number of expressions in their target lists"*).
* **Si no coinciden en tipos de datos y no son implícitamente convertibles** (por ejemplo, intentar unir una columna `INT` con una `DATE` o un `VARCHAR` no numérico en la misma posición): SQL Server devuelve un error de conversión de tipos (por ejemplo: *"Conversion failed when converting the varchar value '...' to data type int"*). Además, el nombre y el tipo final de cada columna del resultado quedan definidos por el primer `SELECT`.