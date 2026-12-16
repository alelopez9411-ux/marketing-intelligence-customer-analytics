# 🛒 Marketing Intelligence & Customer Predictive Analytics

**Análisis del comportamiento de compra en un e-commerce con datos de Google Analytics 4 (BigQuery): del embudo de conversión a un modelo base que prioriza usuarios con mayor probabilidad de comprar.**

![Python](https://img.shields.io/badge/Python-pandas%20%7C%20scikit--learn-2c5f7c) ![SQL](https://img.shields.io/badge/SQL-BigQuery-2c5f7c) ![Colab](https://img.shields.io/badge/Google-Colab-2c5f7c) ![Estado](https://img.shields.io/badge/estado-modelo%20base-c9a45c)

---

## 📌 Resultados clave

| Indicador | Resultado | Periodo |
|---|---|---|
| Usuarios analizados | **22.847** (26.331 sesiones) | 1–7 ene 2021 |
| Ingresos registrados | **USD 7.982** (140 transacciones, 136 usuarios compradores) | 1–7 ene 2021 |
| Conversión usuario → compra | **0,60 %** (136 de 22.736 usuarios con `page_view`) | 1–7 ene 2021 |
| Mayor caída del embudo | `page_view` → `view_item`: solo **15,80 %** continúa | 1–7 ene 2021 |
| Compradores con secuencia cronológica completa en la sesión | **78 de 136** (57,4 %) | 1–7 ene 2021 |
| Base del modelo predictivo | **67.041 usuarios**, **153 compradores futuros** (0,228 %) | 1–31 ene 2021 |
| Regresión Logística | ROC-AUC **0,894** · Recall **0,71** · PR-AUC **0,027** | Prueba: 16.761 usuarios (38 compradores) |
| Random Forest | ROC-AUC **0,842** · Recall **0,45** · PR-AUC **0,058** | Prueba: 16.761 usuarios (38 compradores) |

> ⚠️ **Lectura honesta de los resultados:** el modelo distingue razonablemente bien a los compradores del resto (ROC-AUC alto), pero con una clase tan escasa su **precisión es de solo 1–2 %**. Sirve como **ranking para priorizar**, no como decisión automática. Detalle en las secciones 16 y 19.

### Estado y alcance de este módulo

- **Estado:** análisis descriptivo y **modelo base (*baseline*)**. **No es un modelo listo para producción.**
- **Implementado en este cuaderno:** consultas SQL en BigQuery, análisis de embudo, fuentes de tráfico, productos y comportamiento, reconstrucción de sesiones, estadística descriptiva con correlación de Spearman, y dos modelos de clasificación (Regresión Logística y Random Forest) con evaluación en un conjunto de prueba.
- **No implementado en este cuaderno:** importancia de variables (*feature importance*), validación cruzada, ajuste de hiperparámetros, pruebas de hipótesis o intervalos de confianza (estadística inferencial), segmentación RFM o por clustering, dashboards ni automatizaciones. (Otras fases del repositorio `proyecto-marketing-analytics` cubren dashboards y automatización; este módulo no.)
- **Relación con el resto del repositorio:** este módulo complementa la [Fase 1 (GA4)](../README.md) del proyecto principal. Las cifras de conversión **no son comparables** entre ambos: la Fase 1 usa del 1 de noviembre de 2020 al 31 de enero de 2021 y cuenta como inicio a los usuarios que inician sesión (1,65 %); este módulo usa del 1 al 7 de enero de 2021 para el análisis descriptivo y cuenta como inicio a los usuarios con `page_view` (0,60 %).

---

## 1. Project Overview · Resumen del proyecto

Este proyecto recorre el ciclo completo de un análisis de inteligencia comercial sobre datos de eventos de un e-commerce:

1. **Extracción** de eventos de Google Analytics 4 con SQL en BigQuery.
2. **Exploración** de eventos, ingresos diarios, fuentes de tráfico y productos.
3. **Análisis del embudo y del recorrido** del cliente, a nivel de usuario y de sesión.
4. **Comparación de comportamiento** entre compradores y no compradores.
5. **Modelado predictivo** (Regresión Logística y Random Forest) para estimar quién comprará en los días siguientes, con **ventanas temporales separadas** para evitar fuga de información.

Los datos son una **muestra pública y anonimizada** (Google Merchandise Store), por lo que los resultados describen ese conjunto y **no** representan a una empresa real.

---

## 2. Business Problem · Problema de negocio

Un e-commerce recibe miles de visitas, pero muy pocas terminan en compra. Con esa realidad surgen preguntas que un equipo comercial necesita responder con datos:

- ¿En qué etapa del recorrido se pierden más usuarios?
- ¿Qué fuentes de tráfico traen usuarios que compran?
- ¿Qué productos sostienen los ingresos?
- ¿Qué comportamientos se asocian con la compra?
- ¿Es posible identificar con anticipación a los usuarios con más probabilidad de comprar?

---

## 3. Business Objectives · Objetivos

| # | Objetivo | Dónde se aborda |
|---|---|---|
| 1 | Medir el embudo de conversión y localizar las mayores pérdidas | Secciones 10 y 11 |
| 2 | Comparar el aporte de cada fuente y medio de adquisición | Sección 9 |
| 3 | Identificar los productos líderes por ingresos, volumen y valor por unidad | Sección 13 |
| 4 | Caracterizar el comportamiento de compradores frente a no compradores | Sección 12 |
| 5 | Construir y evaluar un modelo base de predicción de compra futura | Secciones 15 y 16 |

---

## 4. Project Architecture · Arquitectura

```mermaid
flowchart LR
    A[(BigQuery público<br/>GA4 e-commerce)] --> B[SQL<br/>CTE · UNNEST · LAG · COUNTIF]
    B --> C[pandas en Google Colab]
    C --> D[EDA e ingresos]
    C --> E[Embudo y recorrido<br/>usuarios y sesiones]
    C --> F[Comportamiento<br/>compradores vs no compradores]
    C --> G[Base de modelado<br/>ventana de variables 1-21 ene<br/>ventana objetivo 22-31 ene]
    G --> H[Regresión Logística<br/>Random Forest]
    H --> I[Evaluación<br/>ROC-AUC · PR-AUC · Recall · Precision · F1]
```

---

## 5. Technology Stack · Tecnologías

| Capa | Herramientas (las usadas en el cuaderno) |
|---|---|
| Entorno | Google Colab |
| Datos | Google BigQuery (`google-cloud-bigquery`), dataset público GA4 |
| SQL | CTEs, `UNNEST` de campos anidados, funciones de ventana (`LAG`), `COUNTIF`, `SAFE_DIVIDE`, uniones con `JOIN` |
| Análisis | Python: `pandas`, `numpy` |
| Visualización | `matplotlib`, `seaborn` |
| Machine Learning | `scikit-learn`: `Pipeline`, `StandardScaler`, `LogisticRegression`, `RandomForestClassifier`, `train_test_split`, métricas de clasificación |

---

## 6. Data Sources · Fuentes de datos

**Fuente:** `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*` (muestra pública de Google Analytics 4 de la Google Merchandise Store, con identificadores ofuscados).

| Uso | Periodo | Volumen |
|---|---|---|
| Análisis descriptivo, embudo, productos y fuentes | 1–7 de enero de 2021 | 17 tipos de evento · 22.847 usuarios · 26.331 sesiones |
| Variables del modelo | 1–21 de enero de 2021 | 67.041 usuarios |
| Variable objetivo (compra futura) | 22–31 de enero de 2021 | 153 usuarios compradores |

Eventos más frecuentes en los 7 días analizados:

| Evento | Total de eventos | Usuarios únicos |
|---|---|---|
| `page_view` | 85.636 | 22.736 |
| `user_engagement` | 49.952 | 17.074 |
| `session_start` | 26.037 | 22.628 |
| `scroll` | 25.420 | 10.237 |
| `first_visit` | 20.798 | 20.792 |
| `view_item` | 15.143 | 3.592 |
| `view_promotion` | 12.396 | 8.519 |
| `add_to_cart` | 3.012 | 743 |
| `begin_checkout` | 1.617 | 283 |
| `purchase` | 144 | 136 |

> **Qué no contiene el dataset:** costos publicitarios, márgenes ni datos personales. Por eso el proyecto habla de **ingresos**, no de rentabilidad ni de retorno de inversión.

---

## 7. Data Preparation & Data Cleaning · Preparación y calidad de datos

- **Extracción agregada en SQL:** las consultas devuelven tablas ya resumidas (por día, fuente, producto, usuario o sesión).
- **Reconstrucción de sesiones** con el parámetro `ga_session_id` extraído de `event_params`; se descartan los eventos sin identificador de sesión.
- **Usuarios sin `user_pseudo_id`** excluidos.
- **Productos:** el detalle de artículos se obtiene con `UNNEST(items)`. Un mismo producto puede tener varias referencias (`item_id`), por lo que el ranking final **consolida por nombre**. Se excluyen los registros sin identificación (`(not set)`).
- **Conciliación de ingresos (evento vs. producto):**

| Concepto | Valor | Cómo se obtiene |
|---|---|---|
| Ingresos a nivel de **evento de compra** | **USD 7.982** | Suma de `ecommerce.purchase_revenue_in_usd` en los eventos `purchase`; coincide por día y por fuente de tráfico |
| Ingresos a nivel de **detalle de productos** | **USD 7.977** | Suma de `item_revenue_in_usd` en `UNNEST(items)` (209 referencias de producto, 592 unidades) |
| Diferencia pendiente de conciliar | USD 5 (≈ 0,06 %) | 7.982 − 7.977 |
| Registros de artículos incompletos | 6 de 598 | Sin identificación de producto, nombre, cantidad, precio, ingreso ni identificador de transacción válido |

**Cómo se usa cada cifra:** los análisis por día, por fuente de tráfico y de ticket promedio usan los **USD 7.982** del nivel de evento; los rankings de productos usan el detalle de **productos** (consolidado por nombre y sin los registros `(not set)`), por lo que sus totales no necesariamente suman exactamente 7.982.

**Qué se sabe y qué no:** se observó la diferencia de USD 5 y la existencia de 6 registros de artículos incompletos, pero **no se demostró** que estos últimos expliquen la diferencia; queda **pendiente de conciliar**. Se **conservaron los valores originales**, sin imputaciones, para no distorsionar los resultados.

Dato relacionado: en los 7 días hay **144 eventos de compra** y **140 transacciones** (suma diaria de identificadores de transacción distintos), mientras que los usuarios compradores son **136**.

- **Base de modelado:** sin valores nulos y sin usuarios duplicados (0 y 0 en las revisiones del cuaderno).

---

## 8. Exploratory Data Analysis (EDA) · Análisis exploratorio

### Ingresos y transacciones por día

| Fecha | Ingresos (USD) | Transacciones | Ingreso por transacción | Unidades por transacción |
|---|---|---|---|---|
| 1 ene | 975 | 13 | 75,00 | 7,46 |
| 2 ene | 1.026 | 14 | 73,29 | 7,21 |
| 3 ene | 552 | 14 | 39,43 | 4,57 |
| 4 ene | 834 | 16 | 52,12 | 3,94 |
| 5 ene | 1.143 | 28 | 40,82 | 2,14 |
| 6 ene | 2.000 | 31 | 64,52 | 3,74 |
| 7 ene | 1.452 | 24 | 60,50 | 3,79 |
| **Total** | **7.982** | **140** | ≈ 57 (calculado: 7.982 / 140) | |

#### Figura 1 · Ingreso y unidades promedio por transacción

![Ingreso y unidades por transacción](docs/img/02_ingreso_y_unidades_por_transaccion.png)

- **Descripción:** dos series diarias del 1 al 7 de enero: ingreso promedio y unidades promedio por transacción.
- **Interpretación:** el 6 de enero tuvo el mayor ingreso total (USD 2.000) con 31 transacciones. El ticket promedio fue más alto el 1 y 2 de enero (≈ USD 75 y 73) y cayó a USD 39 el 3 de enero, mientras que las unidades por transacción pasaron de 7,5 a 2,1 el 5 de enero.
- **Valor de negocio:** muestra que el ingreso diario depende tanto del número de transacciones como del tamaño de cada compra; con solo 7 días no se pueden separar efectos de calendario, campañas o composición de productos.

---

## 9. Marketing Performance Analysis · Desempeño por fuente de tráfico

| Fuente / medio | Usuarios | Compradores | % compradores | Ingresos (USD) | Ingreso por usuario (USD) |
|---|---|---|---|---|---|
| google / organic | 8.323 | 43 | 0,52 % | 2.697 | 0,32 |
| (direct) / (none) | 5.949 | 32 | 0,54 % | 1.887 | 0,32 |
| (data deleted) | 1.096 | 21 | 1,92 % | 896 | 0,82 |
| shop.googlemerchandisestore.com / referral | 1.725 | 8 | 0,46 % | 770 | 0,45 |
| \<Other\> / \<Other\> | 4.030 | 12 | 0,30 % | 755 | 0,19 |
| \<Other\> / referral | 2.476 | 13 | 0,53 % | 636 | 0,26 |
| google / cpc | 1.186 | 5 | 0,42 % | 236 | 0,20 |
| \<Other\> / organic | 776 | 2 | 0,26 % | 105 | 0,14 |
| \<Other\> / (data deleted) | 16 | 0 | 0,00 % | 0 | 0,00 |

#### Figura 2 · Ingresos por fuente y medio de adquisición

![Ingresos por fuente y medio](docs/img/03_ingresos_por_fuente_y_medio.png)

- **Descripción:** ingresos en USD por fuente, coloreados por medio de adquisición.
- **Interpretación:** Google orgánico (USD 2.697, ≈ 34 % de los ingresos) y el tráfico directo (USD 1.887, ≈ 24 %) concentran la mayor parte; Google CPC aporta USD 236 (≈ 3 %). Las diferencias en la tasa de compradores entre las fuentes principales son pequeñas (0,42 % a 0,54 %) y se basan en pocos compradores (5 a 43 por fuente).
- **Valor de negocio:** orienta dónde mirar primero, pero **no permite concluir cuál canal rinde más**: no hay costos de adquisición (sin ROI, CAC ni ROAS) y los volúmenes son muy bajos.

> **Limitaciones de este análisis:** (1) los ingresos por fuente no son rentabilidad; (2) la suma de usuarios por fuente (25.577) supera a los usuarios únicos (22.847), es decir, un mismo usuario aparece en más de una fuente, así que las tasas por fuente son aproximadas; (3) las categorías `(data deleted)` y `<Other>` agrupan tráfico sin atribución clara.

---

## 10. Customer Journey Analysis · Recorrido del cliente

El recorrido se reconstruyó **por sesión** (`user_pseudo_id` + `ga_session_id`) para comprobar si los eventos ocurren en el orden esperado.

| Etapa | Sesiones |
|---|---|
| Sesiones totales | 26.331 |
| Con producto visto (`view_item`) | 3.944 |
| Con agregado al carrito | 803 |
| Con inicio de checkout | 301 |
| Con compra | 136 |
| **Con la secuencia completa y en orden** (producto → carrito → checkout → compra) | **78** |

De las **58 sesiones con compra y sin secuencia completa**: 3 no registran vista de producto, 44 no registran agregado al carrito, 0 no registran inicio de checkout y 14 tienen los eventos pero **fuera del orden esperado** (11 con el producto registrado después del carrito y 3 con el carrito registrado después del checkout).

#### Figura 3 · Matriz de transiciones entre eventos comerciales

![Matriz de transiciones](docs/img/09_matriz_transiciones_eventos.png)

- **Descripción:** conteo de transiciones entre un evento comercial y el siguiente (`view_item`, `add_to_cart`, `begin_checkout`, `purchase`) dentro de cada sesión, calculado en SQL con la función de ventana `LAG`.
- **Interpretación:** hay 2.293 transiciones de `view_item` a `add_to_cart` y 2.112 en sentido contrario: los usuarios van y vienen entre producto y carrito. `begin_checkout` se repite consigo mismo 1.279 veces: el evento se registra varias veces dentro de una misma sesión. Se registran 141 transiciones de checkout a compra, en 135 sesiones.
- **Valor de negocio:** el recorrido real no es lineal, por lo que un embudo simple subestima la complejidad; también señala que parte de las compras llega por rutas no estándar (por ejemplo, sin evento de carrito), algo a revisar con el equipo de analítica web antes de interpretarlo como comportamiento del cliente o como un tema de medición.

> Las transiciones se calculan solo sobre los cuatro eventos filtrados, por lo que "consecutivo" significa consecutivo dentro de esa secuencia, no en el registro completo.

---

## 11. Conversion Funnel Analysis · Embudo de conversión

| Etapa | Usuarios únicos | Conversión sobre la etapa anterior | Conversión desde el inicio |
|---|---|---|---|
| `page_view` | 22.736 | — | 100,00 % |
| `view_item` | 3.592 | 15,80 % | 15,80 % |
| `add_to_cart` | 743 | 20,68 % | 3,27 % |
| `begin_checkout` | 283 | 38,09 % | 1,24 % |
| `purchase` | 136 | 48,06 % | 0,60 % |

#### Figura 4 · Embudo de conversión del e-commerce (GA4)

![Embudo de conversión](docs/img/01_embudo_conversion.png)

- **Descripción:** usuarios únicos que registraron cada evento entre el 1 y el 7 de enero de 2021.
- **Interpretación:** la mayor pérdida está en el primer paso: solo el 15,8 % de los usuarios con vista de página llega a ver un producto. Después, cada etapa retiene una proporción mayor (20,7 %, 38,1 % y 48,1 %).
- **Valor de negocio:** la mejora con mayor volumen potencial está en llevar visitantes a ver productos (descubrimiento y navegación), mientras que los pasos finales ya convierten a tasas más altas.

> **Nota metodológica:** el embudo cuenta usuarios distintos por evento durante toda la semana; no verifica que cada usuario haya pasado por las etapas previas. El análisis por sesión (sección 10) muestra que sí existen compras sin carrito registrado.

---

## 12. Customer Behavior & Segmentation · Comportamiento y segmentación

### Compradores vs. no compradores (misma ventana de 7 días)

| Métrica promedio | No compradores (22.711) | Compradores (136) |
|---|---|---|
| Eventos por usuario | 10,09 | 118,78 |
| Productos vistos | 0,57 | 16,25 |
| Productos agregados al carrito | 0,10 | 5,95 |
| Inicios de checkout | 0,03 | 6,12 |
| Días activos | 1,05 | 1,46 |

Entre los compradores, el 99,26 % vio productos, el 69,85 % agregó al carrito, el 100 % inició checkout y el 93,38 % vio promociones (frente al 36,95 % de los no compradores).

#### Figura 5 · Comportamiento promedio de compradores y no compradores

![Compradores vs no compradores](docs/img/07_compradores_vs_no_compradores.png)

- **Descripción:** promedio por usuario de productos vistos, agregados al carrito e inicios de checkout, por tipo de usuario.
- **Interpretación:** los compradores interactúan mucho más con productos, carrito y checkout.
- **Valor de negocio:** confirma qué señales de intención acompañan a la compra. **Ojo:** estos indicadores se midieron en el mismo periodo que la compra, así que son una **asociación descriptiva**, no una predicción (el modelo de la sección 15 corrige esto con ventanas separadas).

### Distribución de la actividad por usuario

| Estadístico | Eventos por usuario |
|---|---|
| Media | 10,73 |
| Mediana | 6 |
| Percentil 90 | 19 |
| Percentil 95 | 31 |
| Percentil 99 | 92 |
| Máximo | 1.011 |

#### Figura 6 · Distribución de eventos por usuario

![Distribución de eventos por usuario](docs/img/08_distribucion_eventos_por_usuario.png)

- **Descripción:** histograma del número de eventos registrados por usuario.
- **Interpretación:** distribución con cola larga a la derecha: la mayoría de los usuarios registra pocos eventos (la moda es 5, con 6.540 usuarios) y unos pocos acumulan cientos (el máximo es 1.011).
- **Valor de negocio:** una media de 10,7 eventos esconde que la persona típica hace 6; para segmentar o modelar conviene usar medianas y percentiles, no solo promedios.

### Segmentos por nivel de actividad

| Segmento | Regla (eventos en el periodo) | Usuarios | % de usuarios | Compradores | Conversión |
|---|---|---|---|---|---|
| Actividad baja | ≤ 5 | 9.804 | 42,91 % | 0 | 0,00 % |
| Actividad media | 6 a 19 | 10.871 | 47,58 % | 0 | 0,00 % |
| Actividad alta | ≥ 20 | 2.172 | 9,51 % | 136 | 6,26 % |

Se repitió la segmentación **excluyendo los eventos de compra** del conteo y el resultado fue el mismo: los 136 compradores quedan en el segmento de actividad alta. Esto es esperable: quien compra deja varios eventos de checkout antes, por lo que el segmento **describe** a los compradores, pero no sirve por sí solo para anticiparlos.

---

## 13. Product Performance · Desempeño de productos

El detalle contiene **209 referencias** (208 con ingresos), **592 unidades** y **USD 7.977** en ingresos. Se consolidaron las referencias por nombre.

| # | Producto | Ingresos (USD) | Unidades | Ingreso por unidad (USD) |
|---|---|---|---|---|
| 1 | Google Black Cloud Zip Hoodie | 523 | 9 | 58,11 |
| 2 | Google Women's Puff Jacket Black | 276 | 3 | 92,00 |
| 3 | Google Campus Bike | 240 | 7 | 34,29 |
| 4 | Google Crewneck Sweatshirt Green | 220 | 5 | 44,00 |
| 5 | Google Sherpa Zip Hoodie Charcoal | 220 | 4 | 55,00 |
| 6 | Google Zip Hoodie F/C | 192 | 4 | 48,00 |
| 7 | Google Men's Tech Fleece Vest Charcoal | 189 | 3 | 63,00 |
| 8 | White Google Shoreline Bottle | 188 | 9 | 20,89 |
| 9 | Google Glass Bottle | 177 | 9 | 19,67 |
| 10 | Super G Unisex Joggers | 127 | 4 | 31,75 |

#### Figura 7 · Top 10 productos por ingresos

![Top 10 productos por ingresos](docs/img/04_top10_productos_por_ingresos.png)

- **Descripción:** los diez productos con mayores ingresos en USD tras consolidar referencias.
- **Interpretación:** el Black Cloud Zip Hoodie lidera con USD 523, casi el doble del segundo lugar; siete de los diez productos son prendas (hoodies, chaquetas, sudadera, chaleco y pantalón).
- **Valor de negocio:** los ingresos están concentrados en pocas líneas; priorizar su disponibilidad y visibilidad tiene más impacto potencial que ampliar catálogo.

#### Figura 8 · Unidades vendidas de los productos líderes

![Unidades vendidas](docs/img/05_unidades_vendidas_top10.png)

- **Descripción:** unidades vendidas de esos mismos diez productos.
- **Interpretación:** las botellas (Shoreline y Glass) venden 9 unidades cada una, igual que el hoodie líder, pero con un ingreso por unidad cercano a USD 20, mientras que la chaqueta Women's Puff Jacket Black vendió 3 unidades y llegó a USD 276.
- **Valor de negocio:** volumen e ingreso no coinciden; vender más unidades no implica aportar más dinero.

#### Figura 9 · Relación entre unidades vendidas e ingresos

![Unidades vs ingresos](docs/img/06_unidades_vs_ingresos.png)

- **Descripción:** diagrama de dispersión de unidades frente a ingresos por producto; el tamaño y el color del punto indican el ingreso.
- **Interpretación:** el hoodie líder destaca en ingresos con 9 unidades; la Women's Puff Jacket queda arriba con pocas unidades (alto valor por unidad), y las botellas abajo a la derecha (mucho volumen, poco valor).
- **Valor de negocio:** ayuda a distinguir productos "de volumen" y productos "de valor" para decidir exhibición, inventario y promociones.

Otros hallazgos del detalle (sin consolidar por nombre): el mayor volumen individual fue **Google Pen White (41 unidades, USD 61)** y el mayor ingreso por unidad correspondió al **Google Men's Puff Jacket Black (USD 115)**.

---

## 14. Statistical Analysis · Análisis estadístico

Sobre la base del modelo (67.041 usuarios, 1–21 de enero) se aplicaron estadística descriptiva y correlación de Spearman (adecuada para variables de conteo con distribución sesgada).

**Mediana de actividad según compra futura:**

| Variable | No compradores | Compradores futuros |
|---|---|---|
| Eventos totales | 6 | 44 |
| Páginas vistas | 2 | 13 |
| Productos vistos | 0 | 4 |
| Promociones vistas | 0 | 2 |
| Sesiones | 1 | 2 |

**Porcentaje de usuarios que realizó el evento:**

| Evento | No compradores | Compradores futuros |
|---|---|---|
| Vio productos | 18,42 % | 78,43 % |
| Agregó al carrito | 3,78 % | 43,14 % |
| Inició checkout | 1,69 % | 22,88 % |
| Realizó búsquedas | 4,77 % | 11,11 % |
| Vio promociones | 33,99 % | 90,85 % |

#### Figura 10 · Correlación entre variables de comportamiento (Spearman)

![Correlación de Spearman](docs/img/10_correlacion_variables_comportamiento.png)

- **Descripción:** matriz de correlación de Spearman entre las diez variables de comportamiento.
- **Interpretación:** las asociaciones más fuertes son `total_eventos` con `paginas_vistas` (0,89), `dias_activos` con `sesiones` (0,73) y `compras_previas` con `inicios_checkout` (0,73). Entre las variables hay redundancia (más eventos suele significar más páginas vistas).
- **Valor de negocio:** advierte que varias variables miden lo mismo; es un insumo para decidir qué variables mantener y cómo interpretar los modelos.

**Correlación (Spearman) de cada variable con la compra futura:** `agregados_carrito` 0,098 · `productos_vistos` 0,083 · `inicios_checkout` 0,077 · `paginas_vistas` 0,071 · `sesiones` 0,069 · `total_eventos` 0,067 · `promociones_vistas` 0,067 · `dias_activos` 0,065 · `compras_previas` 0,044 · `busquedas` 0,014. Son asociaciones positivas pero débiles (todas menores a 0,10), algo esperable cuando solo el 0,23 % de los usuarios compra.

> **Alcance:** el cuaderno realiza análisis descriptivo y correlaciones; **no incluye pruebas de hipótesis ni intervalos de confianza**.

---

## 15. Machine Learning & Predictive Modeling · Modelado predictivo

**Pregunta:** dado el comportamiento de un usuario entre el 1 y el 21 de enero, ¿comprará entre el 22 y el 31 de enero?

### Construcción de la base (sin fuga de información)

- **Variables (1–21 ene):** `total_eventos` (sin contar compras), `compras_previas`, `paginas_vistas`, `productos_vistos`, `agregados_carrito`, `inicios_checkout`, `busquedas`, `promociones_vistas`, `dias_activos`, `sesiones`.
- **Objetivo (22–31 ene):** `compra_futura` = 1 si el usuario registró un evento de compra en ese periodo.
- **Tamaño:** 67.041 usuarios, 153 compradores futuros (**0,228 %**).
- **Partición:** 75 % entrenamiento (50.280 usuarios, 115 compradores) y 25 % prueba (16.761 usuarios, **38 compradores**), estratificada por la variable objetivo, con semilla fija.

### Primera iteración documentada

La primera versión usó una ventana más corta (variables del 1 al 5 de enero; compras del 6 al 7). Resultó inviable: **solo 7 compradores entre 13.908 usuarios (0,05 %)**, y una validación mostró que **de 53 compradores del periodo futuro, solo 7 tenían actividad previa** (los otros 46 eran usuarios nuevos). Por eso se **amplió la ventana a todo enero**.

### Modelos

| Modelo | Configuración |
|---|---|
| Regresión Logística | Estandarización de variables, `class_weight="balanced"`, `max_iter=1000` |
| Random Forest | 200 árboles, `class_weight="balanced"`, `max_depth=10`, `min_samples_leaf=5` |

---

## 16. Model Evaluation & Performance · Evaluación

Evaluación sobre el conjunto de prueba (16.761 usuarios; 38 compradores; umbral 0,50).

| Métrica | Regresión Logística | Random Forest |
|---|---|---|
| Verdaderos positivos / falsos negativos | 27 / 11 | 17 / 21 |
| Falsos positivos / verdaderos negativos | 1.881 / 14.842 | 928 / 15.795 |
| Precision (compradores) | 0,014 | 0,018 |
| Recall (compradores) | **0,71** | 0,45 |
| F1-score (compradores) | 0,028 | 0,035 |
| PR-AUC | 0,027 | **0,058** |
| ROC-AUC | **0,894** | 0,842 |

#### Figura 11 · Matriz de confusión de la Regresión Logística

![Matriz de confusión](docs/img/11_matriz_confusion_regresion_logistica.png)

- **Descripción:** aciertos y errores del modelo en el conjunto de prueba (umbral 0,50).
- **Interpretación:** identificó 27 de los 38 compradores (recall 0,71), pero a costa de marcar como posibles compradores a 1.881 usuarios que no compraron.
- **Valor de negocio:** el modelo sirve para **reducir el universo a revisar**, pero cada acción comercial dirigida a los marcados llegaría sobre todo a no compradores; el costo de esa acción debe pesarse frente al valor de capturar un comprador.

#### Figura 12 · Métricas según el umbral de clasificación (Regresión Logística)

![Métricas por umbral](docs/img/12_metricas_segun_umbral.png)

- **Descripción:** precision, recall y F1 para umbrales de 0,1 a 0,7.
- **Interpretación:** al subir el umbral baja el recall (de 1,00 a 0,53) y sube ligeramente la precision (de 0,002 a 0,019); el F1 máximo observado fue 0,037 (umbral 0,7).
- **Valor de negocio:** el umbral es una **decisión de negocio**, no técnica: un umbral bajo captura a casi todos los compradores pero contacta a muchísimos usuarios; uno alto contacta a menos pero deja escapar compradores.

#### Figura 13 · Comparación de modelos predictivos

![Comparación de modelos](docs/img/13_comparacion_modelos.png)

- **Descripción:** las cinco métricas de ambos modelos.
- **Interpretación:** la Regresión Logística tiene mejor recall y ROC-AUC; el Random Forest, mejor precision, F1 y PR-AUC. Frente a una predicción aleatoria (PR-AUC esperado ≈ 0,0023, igual a la proporción de compradores en la prueba), la Regresión Logística es ≈ 12 veces mejor y el Random Forest ≈ 25 veces mejor (cálculo propio a partir de las métricas del cuaderno).
- **Valor de negocio:** ningún modelo es "el mejor" en todo; la elección depende de si importa más no perder compradores (recall) o no desperdiciar contactos (precision).

> **Cómo leer estos resultados:** (1) con 38 compradores en la prueba, las métricas son **muy inestables**; un solo usuario cambia el recall en 2,6 puntos porcentuales; (2) la partición de entrenamiento y prueba es aleatoria sobre usuarios, no hay validación cruzada ni ajuste de hiperparámetros; (3) el modelo es un **punto de partida** (baseline) y no un sistema listo para producción.

---

## 17. Business Insights · Hallazgos

*(Observaciones de los datos, no relaciones causales.)*

1. **El principal punto de pérdida es el descubrimiento de productos:** solo el 15,8 % de los usuarios con vista de página ve un producto.
2. **Los pasos finales retienen mejor:** 48 % de quienes inician checkout compran (en el embudo por usuario).
3. **Los ingresos dependen de pocos canales y productos:** Google orgánico y directo suman ≈ 57 % de los ingresos de la semana, y un hoodie aporta ≈ 6,6 % del total (523 de 7.977).
4. **Volumen y valor no coinciden:** las botellas venden tanto como el hoodie líder, pero con un ingreso por unidad casi tres veces menor (≈ USD 20 frente a USD 58).
5. **Las señales de intención se asocian con la compra:** ver productos, agregar al carrito, iniciar checkout y ver promociones aparecen mucho más entre quienes compran después.
6. **Hay compras sin recorrido estándar:** 44 sesiones de compra sin evento de carrito y 14 con eventos fuera de orden; conviene revisar la medición.

---

## 18. Strategic Recommendations · Recomendaciones

*(Hipótesis para validar con pruebas, no conclusiones del análisis.)*

| Área | Recomendación | Cómo validarla |
|---|---|---|
| Descubrimiento | Mejorar navegación, buscador y bloques de producto en la portada para subir el paso `page_view` → `view_item` | Prueba A/B con la conversión a `view_item` como métrica |
| Remarketing | Usar el ranking del modelo para priorizar audiencias de recordatorio entre quienes agregaron al carrito o iniciaron checkout | Prueba controlada con grupo de control; medir el costo por compra |
| Promociones | Las promociones vistas se asocian con la compra; probar su ubicación y prominencia | Prueba A/B; no asumir causalidad |
| Catálogo | Dar visibilidad a productos de alto valor por unidad (chaquetas, hoodies) | Seguimiento de ingresos por unidad y exposición |
| Atribución | Reducir el tráfico sin atribución (`(data deleted)`, `<Other>`) y registrar costos por canal | Auditoría de etiquetado (UTM) y carga de costos publicitarios |
| Medición | Revisar las compras sin carrito o con eventos desordenados | Auditoría de eventos con el equipo de analítica web |

---

## 19. Project Results · Resultados y alcance

**Lo que el proyecto demuestra:**

- Extracción y transformación de datos de eventos con SQL avanzado (CTE, `UNNEST`, funciones de ventana).
- Análisis de embudo, fuentes, productos y comportamiento con control de calidad y conciliación de cifras.
- Diseño de un problema predictivo **con ventanas temporales separadas**, incluyendo el ajuste de la ventana cuando la primera versión resultó inviable.
- Evaluación con métricas adecuadas a clases desbalanceadas (PR-AUC, recall, precision, F1, ROC-AUC) y análisis de umbrales.

**Limitaciones:**

- **Periodo corto:** 7 días para el análisis descriptivo y 31 días para el modelo; no se capturan estacionalidad ni campañas.
- **Muestra pública:** datos de la tienda demo de Google, no de una empresa real.
- **Sin costos:** no hay ROI, CAC ni rentabilidad.
- **Clase muy escasa:** 153 compradores en total y 38 en prueba; métricas muy inestables.
- **Modelos base:** sin validación cruzada, sin ajuste de hiperparámetros, sin análisis de importancia de variables y sin calibración de probabilidades.
- **Atribución imperfecta:** categorías `(data deleted)` y `<Other>`; usuarios contados en varias fuentes.

**Siguientes pasos:**

- [ ] Análisis de importancia de variables (coeficientes y permutación) y validación cruzada.
- [ ] Ampliar el periodo de datos disponible en el dataset.
- [ ] Calibrar probabilidades y definir el umbral con costos de contacto y valor por compra.
- [ ] Segmentación de clientes con RFM o clustering.
- [ ] Pruebas estadísticas inferenciales (por ejemplo, comparar tasas de conversión entre fuentes con su incertidumbre).

*(Ninguno de estos puntos está implementado en este cuaderno.)*

---

## 20. Repository Structure · Estructura del repositorio

Este módulo vive dentro del repositorio `proyecto-marketing-analytics/`, en su propia carpeta, para no mezclarse con las demás fases:

```
proyecto-marketing-analytics/
├── README.md                          # README principal del proyecto (Fases 1–5)
├── notebooks/                         # cuadernos de las fases principales
├── docs/img/                          # figuras de las fases principales
├── automatizacion/                    # automatización de la fase correspondiente
└── marketing-intelligence-ga4/        # ← este módulo
    ├── README.md                      # este documento
    ├── notebooks/
    │   └── Marketing_Intelligence_Customer_Analytics.ipynb
    └── docs/
        └── img/                       # figuras 01 a 13 usadas en este README
```

### Cómo reproducirlo

1. Abre `marketing-intelligence-ga4/notebooks/Marketing_Intelligence_Customer_Analytics.ipynb` en Google Colab.
2. Autentícate con tu cuenta de Google (`auth.authenticate_user()`).
3. En la celda del cliente de BigQuery, reemplaza `project_id` por **el ID de tu propio proyecto** de Google Cloud.
4. Ejecuta las celdas en orden. El dataset es público; las consultas se ejecutan bajo tu proyecto.

---

## 21. Author & Contact · Autora

**María Alejandra López**, ingeniera industrial y analista de datos y BI.

[LinkedIn](https://www.linkedin.com/in/maria-alejandra-lopez-datos) · [GitHub](https://github.com/alelopez9411-ux)

---

*Fuente de datos: Google Analytics 4 · Muestra pública de e-commerce en BigQuery (Google Merchandise Store). Los resultados corresponden a esa muestra.*
