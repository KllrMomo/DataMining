<div align="center">

# 📘🐰 Unidad 1 · Fundamentos y Preparación de Datos
### *Parcial 1 · Explorar, limpiar y dar forma a los datos* 🍓

</div>

[⬅️ Volver al portafolio](../README.md)

---

## 🌸 ¿De qué trata esta unidad?

Antes de entrenar cualquier modelo hay que **conocer y arreglar los datos**. Aquí trabajé con dos datasets clásicos: el **Titanic** 🚢 y la **Google Play Store** 📱, aprendiendo a explorar, limpiar, escalar y transformar variables.

---

## 📑 Notebooks

### 🐣 00 · Entorno
| # | Notebook | 🍓 Tema |
|:-:|----------|---------|
| 00 | [Test de entorno](./00_Entorno/00_test_entorno.ipynb) | Verificar que Python, Pandas y NumPy funcionan |
| 01 | [Estadística desde cero](./00_Entorno/01_estadistica_desde_cero.ipynb) | Media y desviación estándar manual vs NumPy con 5 millones de datos |

### 🚢 01 · Exploración del Titanic
| # | Notebook | 🍓 Tema |
|:-:|----------|---------|
| 02 | [Primer contacto](./01_Exploracion_Titanic/02_primer_contacto_describe.ipynb) | `describe()`, datos faltantes y outliers con IQR |
| 03 | [Sumarización](./01_Exploracion_Titanic/03_sumarizacion_skew_kurtosis.ipynb) | Asimetría, curtosis y tablas cruzadas |
| 04 | [Interrogatorio de datos](./01_Exploracion_Titanic/04_interrogatorio_de_datos.ipynb) | Supervivencia, muestreo estratificado, imputación por título |

### 📱 02 · Limpieza de la Play Store
| # | Notebook | 🍓 Tema |
|:-:|----------|---------|
| 05 | [Valores nulos](./02_Limpieza_PlayStore/05_valores_nulos.ipynb) | Estrategias de imputación y eliminación |
| 06 | [Duplicados, instalaciones y precios](./02_Limpieza_PlayStore/06_duplicados_instalaciones_precios.ipynb) | Limpieza de tipos y outliers de precio |
| 07 | [Parseo de Size y fechas](./02_Limpieza_PlayStore/07_parseo_size_y_fechas.ipynb) | Unidades, fechas e imputación con mediana |

### 📐 03 · Geometría de datos
| # | Notebook | 🍓 Tema |
|:-:|----------|---------|
| 08 | [Escalamiento y discretización (Titanic)](./03_Geometria_de_Datos/08_escalamiento_discretizacion_titanic.ipynb) | Z-Score, Min-Max, `cut` vs `qcut` |
| 09 | [Escalamiento y discretización (Play Store)](./03_Geometria_de_Datos/09_escalamiento_discretizacion_playstore.ipynb) | Min-Max en variables virales, anomalías |
| 10 | [Transformación logarítmica (Titanic)](./03_Geometria_de_Datos/10_transformacion_log_titanic.ipynb) | `log1p`, asimetría, cardinalidad |
| 11 | [Log y cardinalidad (Play Store)](./03_Geometria_de_Datos/11_log_y_cardinalidad_playstore.ipynb) | Reducción de dimensionalidad y multicolinealidad |

---

## 🍓 Aprendizajes clave

- 🐰 **El 38% de los pasajeros sobrevivió**, pero hubo una brecha enorme: **74.2% de las mujeres vs 18.9% de los hombres**.
- 🐰 La **escala** de las variables distorsiona las distancias euclidianas: sin escalar, la tarifa "aplasta" a la edad.
- 🐰 `np.log1p` corrige asimetrías severas: en `Reviews` el *skew* bajó de **26.6 a 0.05**.
- 🐰 `pd.qcut` balancea las clases; `pd.cut` respeta la distribución real (y puede dejarlas desbalanceadas).
- 🐰 Las columnas de **alta cardinalidad** (`App`, `Name`, `Ticket`) se eliminan para evitar sobreajuste.

---

## 🧰 Datos

Los datasets viven en [`data/`](./data) 🍓 (incluye `playstore_limpio.csv`, generado en el notebook 06).

<div align="center">

```
 (\_/)
 (•ᴥ•)  ¡Siguiente parada: almacenes de datos!
 / >🍓
```
[➡️ Unidades 3 y 4](../Unidad_3_y_4_Almacenes_y_Reglas)

</div>