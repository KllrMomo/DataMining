<div align="center">

# 📗🐰 Parcial #2 · Almacenes de Datos, OLAP y Reglas de Asociación
### *Del espacio multidimensional a las recomendaciones* 🍓

</div>

[⬅️ Volver al portafolio](../README.md)

---

## 🌸 ¿De qué trata este parcial?

Aquí los datos dejan de ser "tablas" y se vuelven **espacios vectoriales** 🌌. Construí almacenes de datos con esquema de estrella ⭐, hice consultas OLAP, descubrí reglas de asociación con Apriori y las filtré con restricciones de negocio.

---

## 📑 Notebooks

### 🌌 01 · Modelo multidimensional
| 📓 Archivo | Notebook | 🍓 Tema | Dataset |
|-----------|----------|---------|---------|
| `01-MultidimensionaModel.ipynb` | [Modelo multidimensional](./01_Modelo_Multidimensional/01-MultidimensionaModel.ipynb) | Matriz X (n×p), distancia euclidiana, Z-Score | Sintético |
| `dimensionalidad.ipynb` | [Maldición de la dimensionalidad](./01_Modelo_Multidimensional/dimensionalidad.ipynb) | Contraste de distancias L1 / L2 según dimensiones | Simulación |
| `02-ScoutingGeo.ipynb` | [Scouting geométrico](./01_Modelo_Multidimensional/02-ScoutingGeo.ipynb) | Reemplazo de Harry Kane, radar 4D | Jugadores 2025-26 |

📄 **Documentos:** [Modelo Multidimensional (PDF)](./01_Modelo_Multidimensional/docs/Modelo_Multidimensional.pdf) · Presentación de jerarquía de operaciones (PDF, en la carpeta [`docs/`](./01_Modelo_Multidimensional/docs))

### ⭐ 02 · Data Warehouse y OLAP
| 📓 Archivo | Notebook | 🍓 Tema | Dataset |
|-----------|----------|---------|---------|
| `02-DataWarehouses.ipynb` | [Esquema de estrella](./02_Data_Warehouse_y_OLAP/02-DataWarehouses.ipynb) | Hechos, dimensiones y pipeline ETL | Banca (sintético) |
| `02-DataWarehouse_homework.ipynb` | [DW de la liga](./02_Data_Warehouse_y_OLAP/02-DataWarehouse_homework.ipynb) | Del archivo plano al modelo de estrella | Jugadores 2025-26 |
| `03-OLAP_operations_exercise.ipynb` | [OLAP en Spotify](./02_Data_Warehouse_y_OLAP/03-OLAP_operations_exercise.ipynb) | Roll-up, Drill-down, Slice y Dice | Spotify 2024 |

### 🛒 03 · Reglas de asociación
| 📓 Archivo | Notebook | 🍓 Tema | Dataset |
|-----------|----------|---------|---------|
| `01-Association_rules_spotify.ipynb` | [Apriori en Spotify](./03_Reglas_de_Asociacion/01-Association_rules_spotify.ipynb) | Colaboraciones entre artistas | Spotify 2024 |
| `02-Assoc_rules_direction_classwork.ipynb` | [GameStore direccional](./03_Reglas_de_Asociacion/02-Assoc_rules_direction_classwork.ipynb) | Confianza asimétrica, leverage, conviction, Zhang | Tienda de videojuegos |

### 🚧 04 · Minería con restricciones
| 📓 Archivo | Notebook | 🍓 Tema | Dataset |
|-----------|----------|---------|---------|
| `03-Constraints_class.ipynb` | [CineCetys](./04_Mineria_con_Restricciones/03-Constraints_class.ipynb) | Restricciones financieras sobre reglas | Cine (sintético) |
| `03-Constraints_workclass.ipynb` | [Amazon Hub](./04_Mineria_con_Restricciones/03-Constraints_workclass.ipynb) | Restricciones anti-monótonas de peso y riesgo | Almacén (sintético) |

---

## 🍓 Aprendizajes clave

- 🐰 Una tabla es una **matriz de características** `X ∈ ℝⁿˣᵖ`; sin estandarizar, la variable de mayor escala domina la distancia.
- 🐰 En alta dimensión las distancias se **concentran** y todos los puntos parecen igual de lejanos (*maldición de la dimensionalidad*).
- 🐰 La métrica de distancia importa: en el scouting, la **Euclidiana** sugirió a **Haaland** como reemplazo de Kane, mientras que la **Manhattan** apunta a **Mbappé**.
- 🐰 El esquema de estrella **desnormaliza a propósito** para acelerar las consultas analíticas.
- 🐰 Una regla con alta **confianza** puede engañar; el **lift**, el **leverage** y la métrica de **Zhang** dicen si la asociación es real.
- 🐰 Las restricciones **anti-monótonas** (como un peso máximo) permiten podar el espacio de búsqueda de Apriori.

---

## 🗂️ Estructura de esta carpeta

```
Parcial #2/
├── 01_Modelo_Multidimensional/
│   ├── 01-MultidimensionaModel.ipynb
│   ├── dimensionalidad.ipynb
│   ├── 02-ScoutingGeo.ipynb
│   └── docs/   (PDFs)
├── 02_Data_Warehouse_y_OLAP/
├── 03_Reglas_de_Asociacion/
├── 04_Mineria_con_Restricciones/
└── dataset/    (players_data-2025_2026.csv)
```

## 🧰 Datos

`players_data-2025_2026.csv` vive en [`dataset/`](./dataset) 🍓. Los datos de Spotify se descargan por URL dentro de los notebooks.

<div align="center">

```
 (\_/)
 (^ᴥ^)
 / >🍓
 ¡Siguiente parada: grafos y clustering!
```
[➡️ Parcial #3](../Parcial%20#3/)

</div>