# Dashboard de análisis de ventas 📊 – Argentina 2024
Análisis de datos de ventas en Argentina durante 2024 mediante un dashboard interactivo.

## 1. Origen de los datos 🗂️

Los datos originales se obtuvieron de la web de Kaggle, son datos sintéticos que luego se combinaron y limpiaron para este proyecto.  
Incluye información de ventas, clientes, productos, categorías y métodos de pago que fueron preparados para construir el dashboard interactivo.
Los datos muestran las ventas en un negocio retail de Argentina para el año 2024

🔗 Enlace al dataset original:  
[Kaggle – Dataset para proyecto BI](https://www.kaggle.com/datasets/dataregina/datasets-para-proyecto-bi?select=ventas.csv)


## 2. Descripción del proyecto 📖

Este proyecto consiste en un **dashboard interactivo de análisis de ventas** en Argentina durante 2024 📊.  
Su objetivo es **identificar los productos, categorías y regiones con mejor desempeño y detectar debilidades**, así como analizar el comportamiento de los clientes 💳.

Para preparar los datos se realizaron los siguientes pasos principales:  
- **Unificación de tablas** 📂 usando Power Query para consolidar todos los archivos en una sola tabla.  
- **Limpieza y transformación** 🧹: eliminación de columnas innecesarias (por ejemplo, `ID_Metodo`, `email`, `Descripcion`), creación de nuevas columnas como `Nombre completo`, y estandarización de valores (por ejemplo, cambiar "completa" a "completada" en la columna Estado).  
- **Detección de errores y duplicados** 🔍: se utilizó formato condicional y la función "Ir a especial" para identificar errores o celdas vacías, y luego se eliminaron duplicados y se corrigieron valores inconsistentes.  

## 🗂️ 3. Estructura del Proyecto

La organización de los archivos y carpetas en este proyecto es la siguiente:

| Archivo / Carpeta                         | Descripción                                                      |
|----------------------------------------|------------------------------------------------------------------|
| `Dashboard_ventas/`                       | Carpeta que contiene el dashboard interactivo.                   |
| └─ `Dashboard_ventas_argentina_2024.xlsx` | Dashboard en Excel con gráficos y métricas clave.                |
| `Datos_originales/`                       | Carpeta con los archivos CSV originales para el análisis.        |
| ├─ `categorias.csv`                       | Datos de categorías de productos.                                |
| ├─ `clientes.csv`                         | Datos de clientes.                                               |
| ├─ `metodos_pago.csv`                     | Datos de métodos de pago.                                        |
| ├─ `productos.csv`                        | Datos de productos.                                              |
| └─ `ventas.csv`                           | Datos de ventas.                                                 |
| `.gitattributes`                          | Archivo de configuración de Git (finales de línea, encoding).    |
| `README.md`                               | Descripción del proyecto, análisis y resultados obtenidos.       |

## 4. Resultados y Conclusiones 📌

- La **categoría de Carnicería** es la más rentable, con **378 pedidos** y **23.483 € en ingresos**.
- Dentro de esta categoría, el producto más rentable es el **Asado**, mientras que los productos con menor rendimiento son **Chorizo** y **Salchicha**.
- La **categoría de Conservas** es la que menos ingresos genera, con **4.265 €** y **261 pedidos**.
- El mayor porcentaje de pedidos cancelados se registró en los meses de **mayo, julio y noviembre**, alcanzando un **12,5 %**, principalmente en el producto **Tortas** de la sección **Panadería**.
- El **método de pago más utilizado** es **Mercado Pago**, mientras que el menos utilizado es **Tarjeta de Crédito**.
- Las regiones que generan mayores ingresos son **Buenos Aires** y **Patagonia**, mientras que **NOA** es la región con menor facturación.
  - En **Cuyo** se observa una mayor proporción de compras de **Panadería**.
  - En **NEA** se registra una mayor proporción de compras de **Conservas** en relación con el promedio general.
- El **16 % de las ventas** (sobre un total de 3.000) **no se completaron** (pendientes + canceladas), siendo la mayoría **ventas pendientes (467)**.
- Los **mejores clientes del año** fueron **Pinchas Stollsteiner**, **Judah Dan** y **Sarita McAsgill**, con un gasto total de **754,03 €**, **639,16 €** y **633,24 €**, respectivamente.
- Los **productos más populares** del período analizado fueron **Cerveza**, **Hamburguesas congeladas** y **Agua Mineral**.

## 5. Herramientas utilizadas 🛠️

- Microsoft Excel (Power Query, fórmulas, formato condicional, tablas dinámicas).
- GitHub para control de versiones y documentación.
