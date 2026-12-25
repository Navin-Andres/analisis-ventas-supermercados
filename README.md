# Proyecto de ventas supermercado usando medidas DAX en Power BI.

## Descripción del proyecto:
Analizar el comportamiento de la ventas para identificar los productos con mayor demanda, las categorias mas rentables y los periodos con mejores resultados de ventas.

## Problematica
El supermercado presenta dificultades para entender el comportamiento de sus ventas debido a que no cuenta un analisis enfocado de su información comercial. En los registro se desconoce cuales son los productos de mayor ingresos, que categorias tiene menor desempeño y los periodos de mes a mes de mayor actividad de ventas. Por esta razón se propone desarrollar un Dashboard en Power Bi que permita analizar las ventas que nos brinde información util para tomar la mejores decisiones.

## Herramientas utilizadas
Power BI, Power Query, Medidas DAX, Excel.

## Analisis realizado:
* Ventas totales por mes.

* Productos con mayores ventas.

* Comportamiento de las ventas por día.

* Precio promedio de los productos.

* Comparación de resultados por región.

## Dashboard
### Primera Pagina de Ventas Productos  
![Dashboard de Ventas](imagenes/1.%20Ventas_Productos_Categorias.png) 

La primera pagina visualiza las ventas totales de los productos vendidos en $ 103.94736 mil esto llevando en el calculo de medidas entre Cantidad*Precio_Unitario, en el marcador muestra 11 mil productos vendidos y el promedio seleccionado. En el informe se visualiza  gracias a las medidas de ventas totales, suma de productos vendidos, promedio de las ventas totales como las graficas de barras agrupadas de mayor ingreso por productos y categorias la barras de columnas apiladas  por ejemplo las ventas totales de cada mes en orden descendentes de junio en $ 10,339 a enero de menor tendencias de ventas $ 255,98, las barra agrupadas las ventas totales por días a la semana. Mostrando en el analisis en la barras circular dividiendo entre ventas totales y productos vendidos para el promedio en los top 10 de produtos. 

### Segunda Pagina Visualización de Pagos y Regiones
![Dashboard de Ventas](imagenes/2.%20Ventas_Regiones_Metodos_Pagos.png) 

En este informe se visualiza el mapa de cada ventas por Regiónes como: Buenos Aires tendencia de ventas 35,73 %, Centro de 19,59 %, Patagonia de 17,85 %, Cuyo de  13,64 %, Nea de 10,82 %, Noa de 2,36 %. En las grafica agrupadas se visualiza cada las ventas totales por metodos de pagos, la otras graficas tendencias de ventas totales por categorias y metodos. La tabla matriz muestra las filas de categorias y las columnas de los metodos de pagos un total estimado de 103,947, la grafica de linea el comportamiento de ventas por dia semana y metodos como el viernes en tendencias de metodos en ventas como mercado pago y transferencias.

### 3. Pagina No 3 Estado de pago y Stock
![Dashboard de Ventas](imagenes/3.%20Ventas_Estado_Stock.png)

En la visualización muestra la matriz de filas de clientes y las columnas de estado de pago como la barra apilada el valor de completada se estima en $ 88,479, pendientes de $ 15,080 y la cancelada de 387,34 permitiendo asi la supervisión y auditoria de ventas central de los supermercados. Las graficas cirular nos visualiza la suma de stock o los productos aún disponibles por mes en diciembre la tendencias de Junio en 942,800 productos disponibles.

## Conclusiones

En el analisis se utilizo los calculos en la medidas del recuento de la las filas de cantidad y precios unitarios de ventas por productos, teniendo los resultados de las ventas totales en $ 103,947 mil, gracias a esta medidas podemos analizar el comportamiento de ventas por ganacias de productos y categorias, mayor tendencias central de ventas de mes y dia a la semana. La segunda pagina el analisis de ventas por cada regiones sabemos que buenos aire es la primera de todos del 35 %, y los metotodos de pagos por regiones como mercado pago y transferencias derivado de 28 %. La tercera pagina se analizo los estados de pagos de cada clientes auditando los datos de tendencias y por productos aún disponibles por mes. 


