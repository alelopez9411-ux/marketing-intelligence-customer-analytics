# Marketing Intelligence & Customer Predictive Analytics

**Análisis del comportamiento de compra en un e-commerce con Google Analytics 4 y BigQuery: desde el embudo de conversión y el recorrido del cliente hasta un modelo base para priorizar usuarios con mayor probabilidad de compra.**

![Python](https://img.shields.io/badge/Python-pandas%20%7C%20scikit--learn-2c5f7c)
![SQL](https://img.shields.io/badge/SQL-BigQuery-2c5f7c)
![Google Colab](https://img.shields.io/badge/Environment-Google%20Colab-f9ab00)
![Machine Learning](https://img.shields.io/badge/ML-Baseline-c9a45c)

---

## 1. Resumen ejecutivo

Este proyecto desarrolla un análisis de inteligencia comercial sobre datos públicos y anonimizados de Google Analytics 4 (GA4), correspondientes a la Google Merchandise Store.

El trabajo integra consultas SQL en BigQuery, análisis exploratorio, evaluación del embudo de conversión, reconstrucción de recorridos por sesión, análisis de fuentes de tráfico y productos, comparación de comportamiento y dos modelos iniciales de clasificación para estimar compras futuras.

### Resultados clave

| Indicador | Resultado | Periodo |
|---|---:|---|
| Usuarios analizados | **22.847** | 1–7 ene 2021 |
| Sesiones | **26.331** | 1–7 ene 2021 |
| Ingresos a nivel de evento | **USD 7.982** | 1–7 ene 2021 |
| Transacciones / usuarios compradores | **140 / 136** | 1–7 ene 2021 |
| Conversión usuario a compra | **0,60 %** (136 de 22.736 usuarios con `page_view`) | 1–7 ene 2021 |
| Paso `page_view` → `view_item` | **15,80 %** | 1–7 ene 2021 |
| Compradores con secuencia completa por sesión | **78 de 136 (57,4 %)** | 1–7 ene 2021 |
| Base de modelado | **67.041 usuarios** | 1–31 ene 2021 |
| Compradores futuros en la base | **153 (0,228 %)** | 22–31 ene 2021 |

### Comparación de modelos

| Métrica | Regresión Logística | Random Forest |
|---|---:|---:|
| ROC-AUC | **0,894** | 0,842 |
| Recall | **0,71** | 0,45 |
| Precision | 0,014 | **0,018** |
| F1-score | 0,028 | **0,035** |
| PR-AUC | 0,027 | **0,058** |

La prueba contiene 16.761 usuarios, de los cuales solo 38 realizaron una compra en el periodo objetivo. Por ello, las métricas son sensibles a pocos casos. La precisión es de aproximadamente 1–2 %: los modelos deben entenderse como una primera herramienta de ranking y priorización, no como decisiones automáticas.

> **Estado:** análisis descriptivo y modelos *baseline*. Este proyecto no presenta un modelo listo para producción.

---

## 2. Problema de negocio

Un e-commerce puede recibir miles de visitas sin convertirlas en compras. El análisis busca responder preguntas relevantes para marketing, comercio electrónico y analítica comercial:

- ¿En qué etapa del recorrido se pierde la mayor cantidad de usuarios?
- ¿Qué fuentes y medios concentran usuarios e ingresos?
- ¿Qué productos destacan por ingresos, volumen y valor por unidad?
- ¿Qué comportamientos se asocian con una compra?
- ¿Puede utilizarse la actividad previa para priorizar usuarios con mayor probabilidad de comprar posteriormente?

## 3. Objetivos

1. Medir el embudo de conversión e identificar puntos de abandono.
2. Analizar el desempeño observado por fuente y medio de tráfico.
3. Identificar productos líderes por ingresos, unidades y valor por unidad.
4. Comparar el comportamiento de compradores y no compradores.
5. Construir y evaluar modelos base de clasificación para compra futura, separando temporalmente las variables y el objetivo.

## 4. Arquitectura del proyecto

```mermaid
flowchart LR
    A[(GA4 público en BigQuery)] --> B[SQL: CTE, UNNEST, LAG, COUNTIF]
    B --> C[Google Colab / pandas]
    C --> D[EDA e ingresos]
    C --> E[Embudo y recorrido por sesión]
    C --> F[Fuentes y productos]
    C --> G[Comportamiento de usuarios]
    G --> H[Base predictiva temporal]
    H --> I[Regresión Logística y Random Forest]
    I --> J[Evaluación: ROC-AUC, PR-AUC, Recall, Precision y F1]
```

## 5. Tecnologías utilizadas

| Área | Herramientas |
|---|---|
| Entorno | Google Colab |
| Consulta de datos | Google BigQuery |
| Lenguaje de consulta | SQL |
| Procesamiento | Python, pandas, NumPy |
| Visualización | Matplotlib, Seaborn |
| Machine Learning | scikit-learn |
| Técnicas SQL | CTE, `UNNEST`, `LAG`, `COUNTIF`, `SAFE_DIVIDE`, `JOIN` |
| Modelos | Regresión Logística y Random Forest |

## 6. Fuente y alcance de los datos

**Dataset:** `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`

Es una muestra pública y anonimizada de eventos de GA4 de Google Merchandise Store. Los resultados describen esta muestra; no representan el desempeño de una empresa real.

| Componente | Periodo | Volumen |
|---|---|---:|
| Análisis descriptivo, embudo, fuentes y productos | 1–7 ene 2021 | 22.847 usuarios y 26.331 sesiones |
| Variables predictivas | 1–21 ene 2021 | 67.041 usuarios |
| Objetivo de compra futura | 22–31 ene 2021 | 153 compradores |

El dataset utilizado no incluye costos publicitarios, márgenes ni datos personales. Por tanto, el análisis habla de ingresos observados y no de rentabilidad, ROI, CAC o ROAS.

## 7. Preparación y calidad de datos

- Extracción y agregación de eventos mediante SQL en BigQuery.
- Extracción de parámetros de eventos y del identificador `ga_session_id`.
- Reconstrucción de sesiones mediante `user_pseudo_id` y `ga_session_id`.
- Exclusión de usuarios sin `user_pseudo_id` y de eventos sin identificador de sesión para el análisis por sesión.
- Desanidación del detalle de productos mediante `UNNEST(items)`.
- Consolidación de referencias de producto por nombre para el ranking.

### Conciliación de ingresos

| Nivel | Ingresos |
|---|---:|
| Eventos `purchase` (`purchase_revenue_in_usd`) | **USD 7.982** |
| Detalle de artículos (`item_revenue_in_usd`) | **USD 7.977** |
| Diferencia pendiente de conciliar | **USD 5 (≈ 0,06 %)** |

El detalle de artículos contiene 209 referencias (208 con ingresos), 592 unidades y 6 registros incompletos de 598. Se observó la diferencia, pero no se demostró que los registros incompletos la expliquen. Se conservaron los valores originales, sin imputaciones.

Los análisis por día y fuente utilizan los USD 7.982 a nivel de evento; los rankings de productos utilizan los USD 7.977 a nivel de artículo. También se observaron 144 eventos `purchase`, 140 transacciones y 136 usuarios compradores: son unidades de conteo diferentes.

## 8. Análisis exploratorio y desempeño comercial

Durante la semana analizada se registraron USD 7.982 en ingresos. El 6 de enero presentó el mayor ingreso diario (USD 2.000 y 31 transacciones). El ingreso promedio por transacción varió entre aproximadamente USD 39 y USD 75.

### Ingresos por fuente y medio

Google orgánico registró USD 2.697 (aproximadamente 34 % de los ingresos) y el tráfico directo USD 1.887 (aproximadamente 24 %). Google CPC registró USD 236.

Estos resultados describen ingresos atribuidos, no rentabilidad del canal. La suma de usuarios por fuente (25.577) supera los 22.847 usuarios únicos porque un usuario puede aparecer asociado a más de una fuente durante el periodo. Las categorías `(data deleted)` y `<Other>` agrupan tráfico sin atribución clara.

## 9. Customer Journey Analysis · Recorrido del cliente

El recorrido se reconstruyó por sesión para revisar el orden de los eventos comerciales.

| Etapa | Sesiones |
|---|---:|
| Sesiones totales | 26.331 |
| Con `view_item` | 3.944 |
| Con `add_to_cart` | 803 |
| Con `begin_checkout` | 301 |
| Con `purchase` | 136 |
| Secuencia completa y en orden | **78** |

De las 58 sesiones con compra sin secuencia completa, 3 no registraron vista de producto, 44 no registraron agregado al carrito y 14 presentaron eventos fuera del orden esperado.

El análisis de transiciones se realizó con `LAG` sobre los cuatro eventos comerciales filtrados. Por tanto, los eventos se consideran consecutivos dentro de esa secuencia filtrada, no necesariamente en el registro completo de GA4.

## 10. Conversion Funnel Analysis · Embudo de conversión

| Evento | Usuarios únicos | Conversión sobre etapa anterior | Conversión desde `page_view` |
|---|---:|---:|---:|
| `page_view` | 22.736 | — | 100,00 % |
| `view_item` | 3.592 | 15,80 % | 15,80 % |
| `add_to_cart` | 743 | 20,68 % | 3,27 % |
| `begin_checkout` | 283 | 38,09 % | 1,24 % |
| `purchase` | 136 | 48,06 % | 0,60 % |

El mayor descenso observado ocurre entre `page_view` y `view_item`: solo el 15,8 % de los usuarios con vista de página registró una vista de producto.

> **Nota metodológica:** el embudo cuenta usuarios únicos por evento durante toda la semana; no verifica que cada usuario haya pasado por todas las etapas anteriores. El análisis de sesiones se presenta por separado.

## 11. Customer Behavior · Comportamiento de usuarios

En la ventana descriptiva de siete días, los compradores registraron más interacciones que los no compradores:

| Métrica promedio por usuario | No compradores | Compradores |
|---|---:|---:|
| Eventos | 10,09 | 118,78 |
| Productos vistos | 0,57 | 16,25 |
| Productos agregados | 0,10 | 5,95 |
| Inicios de checkout | 0,03 | 6,12 |
| Días activos | 1,05 | 1,46 |

La distribución de eventos por usuario presenta una cola larga: media de 10,73 eventos, mediana de 6 y percentil 99 de 92.

Se definieron niveles descriptivos de actividad: baja (hasta 5 eventos), media (6–19) y alta (20 o más). Los 136 compradores quedaron en actividad alta. Esta segmentación describe el comportamiento observado durante el mismo periodo y no debe interpretarse como una segmentación predictiva independiente.

## 12. Product Performance · Desempeño de productos

El detalle de artículos registra 592 unidades y USD 7.977 en ingresos. Las referencias se consolidaron por nombre.

| Producto | Ingresos (USD) | Unidades | Ingreso por unidad (USD) |
|---|---:|---:|---:|
| Google Black Cloud Zip Hoodie | 523 | 9 | 58,11 |
| Google Women's Puff Jacket Black | 276 | 3 | 92,00 |
| Google Campus Bike | 240 | 7 | 34,29 |
| Google Crewneck Sweatshirt Green | 220 | 5 | 44,00 |
| Google Sherpa Zip Hoodie Charcoal | 220 | 4 | 55,00 |
| Google Zip Hoodie F/C | 192 | 4 | 48,00 |
| Google Men's Tech Fleece Vest Charcoal | 189 | 3 | 63,00 |
| White Google Shoreline Bottle | 188 | 9 | 20,89 |
| Google Glass Bottle | 177 | 9 | 19,67 |
| Super G Unisex Joggers | 127 | 4 | 31,75 |

El producto líder por ingresos fue Google Black Cloud Zip Hoodie (USD 523). Las botellas registraron nueve unidades cada una, pero un ingreso por unidad cercano a USD 20. Esto ilustra que volumen e ingreso no son equivalentes.

## 13. Statistical Analysis · Análisis estadístico

Se calcularon estadísticas descriptivas y correlaciones de Spearman sobre variables de comportamiento. Entre las asociaciones observadas destacan:

- `total_eventos` con `paginas_vistas`: 0,89.
- `dias_activos` con `sesiones`: 0,73.
- `compras_previas` con `inicios_checkout`: 0,73.

Las correlaciones entre las variables de comportamiento y la compra futura fueron positivas, pero débiles (todas inferiores a 0,10). El análisis no incluye pruebas de hipótesis ni intervalos de confianza; no se presentan conclusiones causales.

## 14. Machine Learning · Modelado predictivo

**Pregunta de modelado:** dado el comportamiento de un usuario entre el 1 y el 21 de enero, ¿registrará una compra entre el 22 y el 31 de enero?

### Diseño temporal

- **Variables (1–21 ene):** eventos totales sin contar compras, compras previas, páginas vistas, productos vistos, agregados al carrito, inicios de checkout, búsquedas, promociones vistas, días activos y sesiones.
- **Objetivo (22–31 ene):** `compra_futura`, igual a 1 si el usuario registró una compra en el periodo objetivo.
- **Base:** 67.041 usuarios y 153 compradores futuros (0,228 %).
- **Partición:** 75 % entrenamiento (50.280 usuarios, 115 positivos) y 25 % prueba (16.761 usuarios, 38 positivos), estratificada y con semilla fija.

Las ventanas separadas buscan evitar que información posterior al momento de predicción entre en las variables. La partición de usuarios entre entrenamiento y prueba se realizó de forma aleatoria, no mediante validación temporal deslizante.

### Primera iteración

Una primera ventana, con variables del 1 al 5 de enero y objetivo del 6 al 7, produjo solo 7 compradores entre 13.908 usuarios. La revisión mostró que muchos compradores del periodo objetivo no tenían actividad previa en esa ventana. Por ello se amplió la ventana de variables y objetivo al resto de enero.

### Modelos evaluados

| Modelo | Configuración |
|---|---|
| Regresión Logística | Variables estandarizadas, `class_weight="balanced"`, `max_iter=1000` |
| Random Forest | 200 árboles, `class_weight="balanced"`, `max_depth=10`, `min_samples_leaf=5` |

## 15. Model Evaluation · Evaluación de modelos

Resultados sobre el conjunto de prueba (16.761 usuarios; 38 compradores; umbral 0,50):

| Métrica | Regresión Logística | Random Forest |
|---|---:|---:|
| Verdaderos positivos | 27 | 17 |
| Falsos negativos | 11 | 21 |
| Falsos positivos | 1.881 | 928 |
| Verdaderos negativos | 14.842 | 15.795 |
| Precision | 0,014 | 0,018 |
| Recall | **0,71** | 0,45 |
| F1-score | 0,028 | **0,035** |
| PR-AUC | 0,027 | **0,058** |
| ROC-AUC | **0,894** | 0,842 |

La Regresión Logística obtuvo mayor recall y ROC-AUC. Random Forest obtuvo mayor precision, F1 y PR-AUC. No existe un ganador absoluto: la elección depende del equilibrio entre detectar compradores y reducir contactos que no terminan en compra.

La PR-AUC de referencia para un clasificador aleatorio es aproximadamente la proporción de positivos en prueba (0,0023). Las PR-AUC observadas superan esa referencia, aunque siguen siendo bajas en términos absolutos.

### Umbral de clasificación

El análisis de umbrales se realizó para Regresión Logística. Al aumentar el umbral, disminuye el recall y aumenta ligeramente la precision. El umbral debe elegirse considerando la capacidad de contacto, el costo de la acción y el valor esperado de una compra; esos costos no están disponibles en este dataset.

> **Limitaciones del modelo:** solo hay 38 compradores en prueba, por lo que las métricas son inestables; no se implementaron validación cruzada, ajuste de hiperparámetros, calibración de probabilidades ni validación temporal deslizante. El modelo es experimental y no está listo para producción.

## 16. Business Insights · Hallazgos

1. El mayor punto de pérdida del embudo está entre la vista de página y la vista de producto.
2. Google orgánico y tráfico directo concentran una parte importante de los ingresos atribuidos.
3. Los productos con más unidades no necesariamente son los que más ingresos generan.
4. Los compradores muestran mayor interacción con productos, carrito y checkout.
5. Algunas sesiones con compra no muestran el recorrido comercial esperado; conviene revisar la instrumentación de eventos.
6. Los modelos ofrecen señales iniciales para ordenar usuarios, pero la baja precisión limita su uso operativo sin validación adicional.

## 17. Strategic Recommendations · Recomendaciones

Estas recomendaciones son hipótesis para validar, no conclusiones causales:

| Área | Hipótesis de trabajo | Validación sugerida |
|---|---|---|
| Descubrimiento | Mejorar navegación, buscador y exposición de productos | Prueba A/B y medición de `view_item` |
| Remarketing | Priorizar audiencias con señales de intención | Experimento controlado y costo por compra |
| Promociones | Evaluar ubicación y visibilidad de promociones | Prueba A/B |
| Catálogo | Dar visibilidad a productos de alto valor por unidad | Medir ingresos y exposición |
| Atribución | Mejorar etiquetado y registro de costos por canal | Auditoría UTM y datos de inversión |
| Medición | Revisar compras sin carrito o con eventos fuera de orden | Auditoría de implementación GA4 |

## 18. Limitaciones y próximos pasos

### Limitaciones actuales

- El análisis descriptivo cubre siete días y el modelo utiliza enero de 2021.
- La fuente es una muestra pública de una tienda de demostración.
- No hay costos publicitarios ni márgenes para calcular ROI, CAC o ROAS.
- La clase positiva es muy escasa: 153 compradores en la base y 38 en prueba.
- No hay validación cruzada, validación temporal deslizante ni ajuste de hiperparámetros.
- No se implementaron feature importance, RFM, clustering, dashboards ni automatizaciones en este cuaderno.

### Próximas mejoras

- Ampliar el modelado a un periodo mayor y diseñar ventanas temporales de entrenamiento y prueba.
- Incorporar validación temporal y validación cruzada cuando el diseño de datos lo permita.
- Analizar importancia de variables y calibración de probabilidades.
- Definir umbrales con costos de contacto y valor esperado de compra.
- Explorar segmentación RFM y clustering.
- Desarrollar un dashboard y automatizar reportes en una fase posterior.

## 19. Estructura del repositorio

Los archivos de esta versión están publicados en la raíz del repositorio:

```text
marketing-intelligence-customer-analytics/
├── README.md
├── Marketing_Intelligence_Customer_Analytics.ipynb
├── 01_embudo_conversion.png
├── 02_ingreso_y_unidades_por_transaccion.png
├── 03_ingresos_por_fuente_y_medio.png
├── 04_top10_productos_por_ingresos.png
├── 05_unidades_vendidas_top10.png
├── 06_unidades_vs_ingresos.png
├── 07_compradores_vs_no_compradores.png
├── 08_distribucion_eventos_por_usuario.png
├── 09_matriz_transiciones_eventos.png
├── 10_correlacion_variables_comportamiento.png
├── 11_matriz_confusion_regresion_logistica.png
├── 12_metricas_segun_umbral.png
└── 13_comparacion_modelos.png
```

### Cómo reproducir el cuaderno

1. Abre `Marketing_Intelligence_Customer_Analytics.ipynb` en Google Colab.
2. Autentícate con Google mediante el mecanismo de autenticación utilizado en el cuaderno.
3. Configura el ID de tu propio proyecto de Google Cloud donde corresponda.
4. Ejecuta las celdas en orden. Aunque el dataset es público, las consultas de BigQuery se ejecutan bajo el proyecto configurado por quien reproduce el análisis.

## 20. Visualizaciones

Las 13 figuras están incluidas en el repositorio y se muestran a continuación.

### 1. Embudo de conversión

![Embudo de conversión](./01_embudo_conversion.png)

### 2. Ingresos y unidades por transacción

![Ingresos y unidades por transacción](./02_ingreso_y_unidades_por_transaccion.png)

### 3. Ingresos por fuente y medio

![Ingresos por fuente y medio](./03_ingresos_por_fuente_y_medio.png)

### 4. Top 10 productos por ingresos

![Top 10 productos por ingresos](./04_top10_productos_por_ingresos.png)

### 5. Unidades vendidas

![Unidades vendidas](./05_unidades_vendidas_top10.png)

### 6. Unidades frente a ingresos

![Unidades frente a ingresos](./06_unidades_vs_ingresos.png)

### 7. Compradores frente a no compradores

![Compradores frente a no compradores](./07_compradores_vs_no_compradores.png)

### 8. Distribución de eventos por usuario

![Distribución de eventos](./08_distribucion_eventos_por_usuario.png)

### 9. Transiciones entre eventos

![Matriz de transiciones](./09_matriz_transiciones_eventos.png)

### 10. Correlaciones de Spearman

![Correlación de Spearman](./10_correlacion_variables_comportamiento.png)

### 11. Matriz de confusión

![Matriz de confusión](./11_matriz_confusion_regresion_logistica.png)

### 12. Métricas según el umbral

![Métricas según umbral](./12_metricas_segun_umbral.png)

### 13. Comparación de modelos

![Comparación de modelos](./13_comparacion_modelos.png)

## 21. Autora

**María Alejandra López**  
Ingeniera industrial | Analista de Datos y BI

- [LinkedIn](https://www.linkedin.com/in/maria-alejandra-lopez-datos)
- [GitHub](https://github.com/alelopez9411-ux)

---

**Fuente:** Google Analytics 4 · Dataset público de e-commerce en BigQuery (Google Merchandise Store). Los resultados corresponden exclusivamente a la muestra analizada.
