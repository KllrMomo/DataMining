<div align="center">

# 📘🐰 Parcial #1 · Fundamentos y Preparación de Datos
### *Explorar, limpiar y dar forma a los datos* 🍓

</div>

[⬅️ Volver al portafolio](../README.md)

---

## 🌸 ¿De qué trata este parcial?

Antes de entrenar cualquier modelo hay que **conocer y arreglar los datos**. Aquí trabajé con dos datasets clásicos: el **Titanic** 🚢 y la **Google Play Store** 📱, aprendiendo a explorar, limpiar, escalar y transformar variables.

---

## 📑 Notebooks

### 🐣 00 · Entorno
| 📓 Archivo | Notebook | 🍓 Tema |
|-----------|----------|---------|
| `test_entorno.ipynb` | [Test de entorno](./00_Entorno/test_entorno.ipynb) | Verificar que Python, Pandas y NumPy funcionan |
| `02-DirtyWork.ipynb` | [Estadística desde cero](./00_Entorno/02-DirtyWork.ipynb) | Media y desviación estándar manual vs NumPy con 5 millones de datos |

### 🚢 01 · Exploración del Titanic
| 📓 Archivo | Notebook | 🍓 Tema |
|-----------|----------|---------|
| `primer_CV.ipynb` | [Primer contacto](./01_Exploracion_Titanic/primer_CV.ipynb) | `describe()`, datos faltantes y outliers con IQR |
| `sumarizacion.ipynb` | [Sumarización](./01_Exploracion_Titanic/sumarizacion.ipynb) | Asimetría, curtosis y tablas cruzadas |
| `interr_Datos.ipynb` | [Interrogatorio de datos](./01_Exploracion_Titanic/interr_Datos.ipynb) | Supervivencia, muestreo estratificado, imputación por título |

### 📱 02 · Limpieza de la Play Store
| 📓 Archivo | Notebook | 🍓 Tema |
|-----------|----------|---------|
| `quirofanoDatos.ipynb` | [Valores nulos](./02_Limpieza_PlayStore/quirofanoDatos.ipynb) | Estrategias de imputación y eliminación |
| `parserTensores.ipynb` | [Duplicados, instalaciones y precios](./02_Limpieza_PlayStore/parserTensores.ipynb) | Limpieza de tipos y outliers de precio |
| `parseAvanzado.ipynb` | [Parseo de Size y fechas](./02_Limpieza_PlayStore/parseAvanzado.ipynb) | Unidades, fechas e imputación con mediana |

### 📐 03 · Geometría de datos
| 📓 Archivo | Notebook | 🍓 Tema |
|-----------|----------|---------|
| `05-DataGeometry_1.ipynb` | [Escalamiento y discretización (Titanic)](./03_Geometria_de_Datos/05-DataGeometry_1.ipynb) | Z-Score, Min-Max, `cut` vs `qcut` |
| `05-DataGeometry_2.ipynb` | [Escalamiento y discretización (Play Store)](./03_Geometria_de_Datos/05-DataGeometry_2.ipynb) | Min-Max en variables virales, anomalías |
| `06-DataGeometry-1.ipynb` | [Transformación logarítmica (Titanic)](./03_Geometria_de_Datos/06-DataGeometry-1.ipynb) | `log1p`, asimetría, cardinalidad |
| `06-DataGeometry-2.ipynb` | [Log y cardinalidad (Play Store)](./03_Geometria_de_Datos/06-DataGeometry-2.ipynb) | Reducción de dimensionalidad y multicolinealidad |

---

## 🍓 Aprendizajes clave

- 🐰 **El 38% de los pasajeros sobrevivió**, pero hubo una brecha enorme: **74.2% de las mujeres vs 18.9% de los hombres**.
- 🐰 La **escala** de las variables distorsiona las distancias euclidianas: sin escalar, la tarifa "aplasta" a la edad.
- 🐰 `np.log1p` corrige asimetrías severas: en `Reviews` el *skew* bajó de **26.6 a 0.05**.
- 🐰 `pd.qcut` balancea las clases; `pd.cut` respeta la distribución real (y puede dejarlas desbalanceadas).
- 🐰 Las columnas de **alta cardinalidad** (`App`, `Name`, `Ticket`) se eliminan para evitar sobreajuste.

---

## 🗂️ Estructura de esta carpeta

```
Parcial #1/
├── 00_Entorno/
│   ├── test_entorno.ipynb
│   └── 02-DirtyWork.ipynb
├── 01_Exploracion_Titanic/
│   ├── primer_CV.ipynb
│   ├── sumarizacion.ipynb
│   └── interr_Datos.ipynb
├── 02_Limpieza_PlayStore/
│   ├── quirofanoDatos.ipynb
│   ├── parserTensores.ipynb
│   └── parseAvanzado.ipynb
├── 03_Geometria_de_Datos/
│   ├── 05-DataGeometry_1.ipynb
│   ├── 05-DataGeometry_2.ipynb
│   ├── 06-DataGeometry-1.ipynb
│   └── 06-DataGeometry-2.ipynb
└── data/
    └── playstore_limpio.csv
```

## 🧰 Datos

Los datasets viven en [`data/`](./data) 🍓 (incluye `playstore_limpio.csv`, generado en `parserTensores.ipynb`).

<div align="center">

```
 (\_/)
 (•ᴥ•)
 / >🍓
   ¡Siguiente parada: almacenes de datos!
```
[➡️ Parcial #2](../Parcial%20%232)

</div>