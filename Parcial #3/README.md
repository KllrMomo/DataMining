<div align="center">

# 🕸️🐰 Parcial #3 · Grafos y Clustering
### *De las tablas a las redes, y de los puntos a los grupos* 🍓

</div>

[⬅️ Volver al portafolio](../README.md)

---

## 🌸 ¿De qué trata este parcial?

Primero aprendí a ver los datos como **redes** 🕸️: extraje grafos de logs de vuelos, compras, retweets y seguidores, y los usé para **cazar bots, granjas de trolls y falsos influencers**. Después pasé a **clustering** 🎯: Modelos de Mezcla Gaussiana, K-Means y DBSCAN, para segmentar jugadores y decidir dónde poner centros de distribución en Baja California.

---

## 📑 Notebooks

### 🕸️ Grafos
| 📓 Archivo | Notebook | 🍓 Tema | Datos |
|-----------|----------|---------|-------|
| `01-intro_graphs.ipynb` | [Intro a grafos](./Graphs/01-intro_graphs.ipynb) | `G = (V, E)`, matriz vs lista de adyacencia, red de vuelos | `vuelos_10k.csv` |
| `02-Graph_extraction.ipynb` | [Extracción de grafos](./E-Commerce/02-Graph_extraction.ipynb) | Redes de Twitch con pesos y co-ocurrencia de productos | `twitch_raids_y_collabs.csv`, `compras_ecommerce.csv` |
| `04-Muplitex_graphs.ipynb` | [Grafos multiplex](./Red%20Multiplex/04-Muplitex_graphs.ipynb) | `MultiGraph`, slicing de capas, granja de trolls | `api_troll_farm.json` |
| `fakeInfluencer.ipynb` | [Cazando al falso influencer](./Asincrona/fakeInfluencer.ipynb) | Centralidad, PageRank y coeficiente de clustering | `export_api_influencers.csv` |

### 🎯 Clustering
| 📓 Archivo | Notebook | 🍓 Tema | Datos |
|-----------|----------|---------|-------|
| `Gaussian.ipynb` | [Gaussian Mixture Models](./Clusters/Gaussian.ipynb) | GMM con EM en 3 escenarios de jugadores | `comportamiento_jugadores.csv` |
| `California.ipynb` | [Logística en Baja California](./Log%C3%ADstica%20en%20Baja%20California/California.ipynb) | K-Means (CEDIS) vs DBSCAN (zonas calientes) | `logistica_baja_california.csv` |

📄 **Presentación en equipo:** [Gaussian Mixture Models (PDF)](./Presentacion/Gaussian_Mixture_Models.pdf) · *Kamila Santos, Raul Valdes, Ramiro Cruz y Mayrin Peredia*

---

## 🍓 Aprendizajes clave

### 🕸️ Grafos
- 🐰 En la red de vuelos (**3,253 aeropuertos y 9,743 rutas**) la matriz de adyacencia es 99.9% ceros y pesa **~78 veces más** que la lista de aristas (80.7 MB vs 1.0 MB).
- 🐰 En la red de compras todos los productos están conectados entre sí (densidad 1.0), así que la *degree centrality* empata a todos. Hay que usar la **fuerza ponderada**: el producto ancla fue la **Webcam 1080p**.
- 🐰 Un grafo **multiplex** conserva varias relaciones entre los mismos nodos. Al rebanar la capa `Misma_Tarjeta` apareció un anillo de **6 bots** que compartían un mismo método de pago.
- 🐰 **Popularidad ≠ autenticidad:** `AMATEUR_1` tenía 47 seguidores y el mayor PageRank, pero su coeficiente de clustering era **0** (sus seguidores no se conocen entre sí), señal de seguidores comprados. `GARNACHO` (clustering 0.13) fue el influencer real.

### 🎯 Clustering
- 🐰 **GMM** funciona con grupos en forma de campana (*Economía del juego*), pero **falla con anillos y medias lunas**, porque cada componente es una elipse con un solo centro.
- 🐰 **K-Means** obliga a que todos los puntos pertenezcan a un grupo y coloca centroides en el promedio, incluso donde no hay ciudades. **DBSCAN** agrupa por densidad y deja el ruido aparte.
- 🐰 Con DBSCAN aparecieron tres manchas urbanas reales: **Tijuana, Ensenada y Valle de Guadalupe**.

---

## 🗂️ Estructura de esta carpeta

```
Parcial #3/
├── Graphs/                         ← 01-intro_graphs + vuelos_10k.csv
├── E-Commerce/                     ← 02-Graph_extraction + compras_ecommerce.csv
├── Red Multiplex/                  ← 04-Muplitex_graphs + api_troll_farm.json
├── Asincrona/                      ← fakeInfluencer + export_api_influencers.csv
├── Clusters/                       ← Gaussian + comportamiento_jugadores.csv
├── Logística en Baja California/   ← California + logistica_baja_california.csv
└── Presentacion/                   ← Gaussian_Mixture_Models.pdf
```

## 🧰 Datos

Cada notebook vive en la misma carpeta que sus datos 🍓, así que se leen con rutas simples (por ejemplo `pd.read_csv('vuelos_10k.csv')`).

<div align="center">

```
 (\_/)
 (^ᴥ^)
 / >🍓
 ¡Casi terminamos! Solo falta la competencia
```
[➡️ Hackeando el Algoritmo de TikTok](../competencia-kaggle-uno) · [➡️ Operación Cazadores de Bots](../competencia-kaggle-dos)

</div>