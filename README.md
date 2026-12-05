# sql-select-fundamentals

Primeras consultas SQL de TechStore sobre la tabla `sales`, escritas para el equipo de finanzas. El archivo `consultas_basicas.sql` contiene tres consultas:

1. **Exploración general:** `SELECT *` para conocer la estructura completa de la tabla.
2. **Selección específica:** solo `customer_id`, `product_id` y `total_amount`, que es lo que finanzas necesita.
3. **Alias en español:** `order_date`, `product_name` y `quantity` renombradas como `fecha_pedido`, `nombre_producto` y `cantidad_unidades`.

## Cómo ejecutarlo (SQL Server / SSMS)

1. Ejecutá el script de preparación de más abajo. Crea la base `TechStore_Practica` y la tabla `sales` con 10 ventas.
2. Abrí `consultas_basicas.sql`, elegí la base `TechStore_Practica` en el desplegable de SSMS y ejecutalo con **F5**. Se obtiene un resultado por consulta.

### Script de preparación

```sql
IF DB_ID('TechStore_Practica') IS NULL
    CREATE DATABASE TechStore_Practica;
GO

USE TechStore_Practica;
GO

DROP TABLE IF EXISTS sales;

CREATE TABLE sales (
    order_id       INT,
    order_date     DATE,
    customer_id    INT,
    product_id     INT,
    product_name   VARCHAR(100),
    category       VARCHAR(50),
    quantity       INT,
    unit_price     DECIMAL(10,2),
    total_amount   DECIMAL(10,2)
);

INSERT INTO sales VALUES (1001, '2024-01-05', 201, 301, 'Laptop Pro 15',      'Computación', 2, 1200.00, 2400.00);
INSERT INTO sales VALUES (1002, '2024-01-08', 202, 302, 'Mouse Inalámbrico',  'Accesorios',  5,   28.00,  140.00);
INSERT INTO sales VALUES (1003, '2024-01-12', 203, 303, 'Monitor 4K 27"',     'Computación', 1,  450.00,  450.00);
INSERT INTO sales VALUES (1004, '2024-01-15', 201, 304, 'Teclado Mecánico',   'Accesorios',  3,   95.00,  285.00);
INSERT INTO sales VALUES (1005, '2024-02-03', 204, 305, 'Auriculares BT Pro', 'Audio',       2,  120.00,  240.00);
INSERT INTO sales VALUES (1006, '2024-02-10', 202, 301, 'Laptop Pro 15',      'Computación', 1, 1200.00, 1200.00);
INSERT INTO sales VALUES (1007, '2024-02-18', 205, 306, 'SSD Externo 1TB',    'Almacenamiento', 3, 130.00, 390.00);
INSERT INTO sales VALUES (1008, '2024-03-05', 203, 302, 'Mouse Inalámbrico',  'Accesorios',  8,   28.00,  224.00);
INSERT INTO sales VALUES (1009, '2024-03-12', 204, 303, 'Monitor 4K 27"',     'Computación', 2,  450.00,  900.00);
INSERT INTO sales VALUES (1010, '2024-03-20', 205, 304, 'Teclado Mecánico',   'Accesorios',  4,   95.00,  380.00);
```

## Resultados

**Consulta 2** (10 filas, se muestran las primeras 3):

| customer_id | product_id | total_amount |
|---|---|---|
| 201 | 301 | 2400.00 |
| 202 | 302 | 140.00 |
| 203 | 303 | 450.00 |

**Consulta 3** (10 filas, se muestran las primeras 3):

| fecha_pedido | nombre_producto | cantidad_unidades |
|---|---|---|
| 2024-01-05 | Laptop Pro 15 | 2 |
| 2024-01-08 | Mouse Inalámbrico | 5 |
| 2024-01-12 | Monitor 4K 27" | 1 |

## ¿Por qué es mala práctica usar `SELECT *` en producción?

`SELECT *` sirve para explorar una tabla nueva, pero en un reporte que se usa todos los días trae problemas concretos:

- **Rendimiento:** devuelve las 9 columnas de `sales` aunque finanzas solo mire 3. Cada columna de más es dato que el servidor lee, envía por la red y el reporte tiene que procesar. Además, impide que el motor resuelva la consulta solo con un índice que cubra esas 3 columnas. Con 10 filas no se nota; con 10 millones de ventas, sí.
- **Mantenibilidad:** el resultado depende de cómo esté armada la tabla. Si mañana alguien agrega `descuento` o cambia el orden de `unit_price` y `quantity`, el reporte de finanzas cambia de forma o se rompe sin que nadie haya tocado la consulta. Con `SELECT customer_id, product_id, total_amount` el resultado es siempre el mismo, y quien lee la consulta sabe qué datos usa.
- **Seguridad:** si a `sales` se le agrega una columna sensible (por ejemplo, el email o el método de pago del cliente), un `SELECT *` la expone en todos los reportes sin que nadie lo decida. Pedir solo lo necesario evita filtraciones de datos por accidente.

**Ejemplo:** finanzas pidió identificar al cliente, el producto y el monto de cada compra. En lugar de `SELECT * FROM sales`, la consulta es `SELECT customer_id, product_id, total_amount FROM sales`: 3 columnas en vez de 9, y el resultado no cambia si la tabla evoluciona.

## ¿Por qué son importantes los alias para un stakeholder no técnico?

Los nombres de columna están pensados para quien diseña la base de datos, no para quien lee el reporte. Una persona de finanzas que ve `total_amount` o `quantity` tiene que adivinar qué significan y por qué están en inglés. Un alias traduce el dato a su idioma y a su contexto de negocio, sin tocar la tabla.

**Ejemplo con el reporte de ventas:** la primera fila del resultado sin alias es

| order_date | product_name | quantity |
|---|---|---|
| 2024-01-05 | Laptop Pro 15 | 2 |

y con alias queda

| fecha_pedido | nombre_producto | cantidad_unidades |
|---|---|---|
| 2024-01-05 | Laptop Pro 15 | 2 |

Con el monto pasa lo mismo: `total_amount AS monto_total` convierte `2400.00` bajo un nombre técnico en un "monto total" que cualquiera de finanzas entiende sin pedir un diccionario de datos. Los alias usan `snake_case` y no espacios (`monto_total`, no `Monto Total`), porque con espacios la consulta falla.

**Autora:** Micaela Vincenzetti
