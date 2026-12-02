# 🗂️ Proyecto 5: Catálogo y Ventas — Spark + Docker + Jupyter

Pipeline ETL con **PySpark** que une el catálogo de productos y fabricantes con **841,148 ventas reales** (`pdi_sales.csv`) para responder preguntas de negocio:

- ¿Cuáles son los **5 fabricantes** con más ingresos?
- ¿Qué **categoría** de producto genera más ingresos?
- ¿Cuántas ventas son **"Alta"** (Revenue > 500) y cuántas **"Normal"**?
- ¿En qué **país vende más cada fabricante**? (SQL sobre Parquet)

**Materia:** Manejo Masivo de Datos (Big Data) · **Profesor:** Jose Javier Moya Moya

## Equipo

| Integrante | Parte |
|---|---|
| René Nicolas | Entorno Docker, sesión de Spark, descarga de datos |
| Gustavo Adalid | Actividad 1: carga de las 3 tablas |
| Betel Zurisadai | Actividad 2: joins encadenados |
| Germán Eduardo | Actividades 3 y 4: ranking y categorización |
| Jeshua Vera | Actividades 5 y 6: Parquet + SQL, conclusiones |

## Datos

Del repositorio del profesor [`josepgarcia/datos`](https://github.com/josepgarcia/datos). El notebook los descarga solo a `DATOS/` (carpeta ignorada por Git).

| Fichero | Separador | Columnas |
|---|---|---|
| `pdi_product.csv` | `,` | ProductID, Product, Category, Segment, ManufacturerID |
| `pdi_manufacturer.csv` | `;` | ManufacturerID, Manufacturer |
| `pdi_sales.csv` | `;` | ProductID, Date, Zip, Units, Revenue, Country |

## Cómo ejecutarlo

Requisitos: **Docker Desktop** (Windows/Mac) o Docker + Docker Compose (Linux) y Git.

```bash
git clone https://github.com/reneacostalopez59-pixel/proyecto5-catalogo-ventas-spark.git
cd proyecto5-catalogo-ventas-spark
docker compose up -d
```

1. Abrir **http://localhost:8888** · token: `bigdata`
2. En Jupyter entrar a `work/` → `catalogo_ventas.ipynb`
3. Menú **Run → Run All Cells**
4. Mientras corre, la Spark UI está en **http://localhost:4040**

Para apagar: `docker compose down`

## Estructura

```
catalogo-ventas/
├── docker-compose.yml      # contenedor Jupyter + PySpark
├── catalogo_ventas.ipynb   # notebook con las 6 actividades
├── README.md
├── EQUIPO.md               # reparto de tareas y flujo de trabajo en Git
├── .gitignore              # excluye DATOS/, parquet, checkpoints
└── DATOS/                  # (no se sube) CSV descargados + salida Parquet
```

## Técnicas usadas

`spark.read.csv` con `sep` distinto por fichero · `left join` encadenado con verificación de conteos · `groupBy/agg` · Window Functions (`rank`, participación %) · `when/otherwise` · escritura y lectura en **Parquet** · `createOrReplaceTempView` + `spark.sql` con `ROW_NUMBER() OVER (PARTITION BY ...)`.

## Resultados
## Carga de las 3 tablas (Actividad 1)

Cada archivo usa un separador distinto, así que cada uno se lee con su `sep`:

| Tabla | Archivo | Separador | Columnas | Filas |
|---|---|---|---|---|
| Productos | `pdi_product.csv` | `,` | ProductID, Product, Category, Segment, ManufacturerID | ___ |
| Fabricantes | `pdi_manufacturer.csv` | `;` | ManufacturerID, Manufacturer | ___ |
| Ventas | `pdi_sales.csv` | `;` | ProductID, Date, Zip, Units, Revenue, Country | 841,147 |

```python
productos   = spark.read.csv("DATOS/pdi_product.csv",      header=True, sep=",", inferSchema=True)
fabricantes = spark.read.csv("DATOS/pdi_manufacturer.csv", header=True, sep=";", inferSchema=True)
ventas      = spark.read.csv("DATOS/pdi_sales.csv",        header=True, sep=";", inferSchema=True)
```

Con `header=True` la primera fila se usa como nombres de columna, e `inferSchema=True` deduce los tipos. Si el separador es incorrecto, Spark lee toda la fila como una sola columna y los joins fallan.

![Carga de las 3 tablas](capturas/carga_tablas.png)

## Preguntas y respuestas

**1. ¿Cuáles son los 5 fabricantes con más ingresos?**
VanArsdel (213.31 M, 51.01 %), Natura (69.60 M, 16.64 %), Aliqui (43.76 M, 10.46 %), Currus (28.79 M, 6.89 %) y Pirum (28.61 M, 6.84 %). VanArsdel por sí solo genera más de la mitad de los ingresos.

![Top 5 fabricantes](capturas/top5_fabricantes.png)

**2. ¿Qué categoría de producto genera más ingresos?**
Urban, con 353.03 M (84.42 % del total). Le siguen Rural (11.56 %), Youth (2.06 %) y Mix (1.97 %).

![Ingresos por categoría](capturas/categorias.png)

**3. ¿Cuántas ventas son "Alta" (Revenue > 500) y cuántas "Normal"?**
333,617 ventas "Alta" (294.30 M de ingreso) y 507,530 "Normal" (123.88 M). Las "Alta" son menos del 40 % de las ventas, pero aportan cerca del 70 % del ingreso.

![Alta vs Normal](capturas/alta_normal.png)

**4. ¿En qué país vende más cada fabricante?**
Francia para 10 de los 14 fabricantes (Natura, Aliqui, Pirum, Currus, Abbas, Quibus, Leo, Fama, Pomum y Palma) y Alemania para 4 (VanArsdel, Barba, Victoria y Salvus).

![País top por fabricante](capturas/pais_top.png)

**Extra: Parquet vs CSV.** El Parquet pesa 6.97 MB contra 38.84 MB del CSV de ventas, aunque además incluye producto, categoría y fabricante.

## Conclusión del equipo

El pipeline en Spark une las tres tablas sin perder ni duplicar filas (841,147 ventas antes y después de los joins). El negocio depende mucho de pocos actores: un fabricante (VanArsdel), una categoría (Urban) y dos países (Francia y Alemania) concentran la mayor parte de los ingresos. Aprendimos a manejar CSV con separadores distintos, a verificar llaves duplicadas, a categorizar con `when/otherwise`, y a guardar y consultar en Parquet con SQL, que ocupa mucho menos espacio que el CSV. Trabajar con Git y Docker nos permitió que todo el equipo pudiera reproducir los mismos resultados.
