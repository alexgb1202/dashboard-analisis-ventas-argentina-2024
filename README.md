# Dashboard de análisis de ventas 📊 – Argentina 2024
Análisis de datos de ventas en Argentina durante 2024 mediante un dashboard interactivo.

## 1. Origen de los datos 🗂️

El dataset original se obtuvo de la web de Kaggle, y luego se combinó y limpió para este proyecto.  
Incluye información de ventas, clientes, productos, categorías y métodos de pago que fueron preparados para construir el dashboard interactivo.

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

## 4. Resultados y Conclusiones

