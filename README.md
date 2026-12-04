# Market Basket Analysis con PySpark

Análisis de canasta de compra (*Market Basket Analysis*) en Python y Apache PySpark para identificar productos comprados juntos con frecuencia, calcular métricas de asociación (**Soporte**, **Confianza** y **Lift**), consultar recomendaciones por producto y exportar las reglas a CSV.

## Dataset y resultados del notebook

El flujo descarga `Retail.csv` desde `https://raw.githubusercontent.com/shizakhalidi/Retail-Sales-Data-EDA/main/Retail.csv` y lo carga en una sesión local de Spark (`local[*]`, 8 particiones de *shuffle*).

* **Columnas detectadas en el dataset:** `OrderNumber`, `ProductName`, `Color`, `Category`, `Subcategory`, `ListPrice`, `Orderdate`, `Duedate`, `Shipdate`, `PromotionName`, `SalesRegion`, `OrderQuantity`, `UnitPrice`, `SalesAmount`, `DiscountAmount`, `TaxAmount` y `Freight`.
* **Tickets únicos procesados (`order_id`):** `1871`.
* **Archivo exportado:** `reglas_market_basket.csv` (generado y descargado mediante `google.colab.files`).

## Estructura del notebook

1. **Inicialización y carga:** Crea la `SparkSession` (`MarketBasketAnalysis`), descarga `/tmp/Retail.csv`, lee el CSV con encabezado e inferencia de esquema e imprime el esquema y las primeras 5 filas.
2. **Limpieza y preparación de canastas:** Selecciona `OrderNumber` (`order_id`) y `ProductName` (`product`), convierte a cadena, recorta espacios, filtra nulos o vacíos y elimina duplicados por par `("order_id", "product")`.
3. **Cálculo de métricas de asociación:**
   * Calcula el soporte individual de cada producto (`freq_item / total_orders`).
   * Realiza un *self-join* por `order_id` con `a.product < b.product` para evitar pares duplicados o invertidos.
   * Calcula `support_pair`, `confidence_a_to_b`, `confidence_b_to_a` y `lift = support_pair / (support_a * support_b)`.
   * Filtra combinaciones con `freq_pair >= 5` y `lift > 1.0`, ordenadas de forma descendente por `lift` y `confidence_a_to_b`.
4. **Formato legible:** Construye `reglas_legibles` con `regla_asociacion` (`prod_a  --->  prod_b`), `tickets_juntos`, `soporte_%`, `confianza_A_B_%` y `lift` redondeado a 2 decimales.
5. **Función de recomendación:** Define `recomendar_productos(nombre_producto, top_n=5)` para listar productos asociados ordenados por `lift` y `probabilidad_%` (por ejemplo, `"HL Road Frame - Black, 48"`).
6. **Exportación:** Convierte `reglas_legibles` a Pandas, guarda `reglas_market_basket.csv` y dispara la descarga en Google Colab.

## Ejecución en Google Colab o entorno local

1. Abre el notebook en **Google Colab** (o en un entorno con `pyspark`, `pandas` y acceso a internet para descargar el CSV).
2. Ejecuta las celdas en orden de arriba hacia abajo.
3. Si usas otro archivo CSV, ajusta `url` y las columnas `order_col` y `product_col` antes de ejecutar la limpieza.