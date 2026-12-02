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
| Integrante 1 | Entorno Docker, sesión de Spark, descarga de datos |
| Integrante 2 | Actividad 1: carga de las 3 tablas |
| Integrante 3 | Actividad 2: joins encadenados |
| Integrante 4 | Actividades 3 y 4: ranking y categorización |
| Integrante 5 | Actividades 5 y 6: Parquet + SQL, conclusiones |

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
git clone https://github.com/USUARIO/catalogo-ventas.git
cd catalogo-ventas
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

*(Completar con los números del notebook ejecutado.)*
