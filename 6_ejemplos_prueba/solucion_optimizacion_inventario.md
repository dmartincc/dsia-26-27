# Solución — Sistema autónomo de optimización de inventario (RetailPlus)

> Solución modelo. Cada apartado termina con **"Para la nota máxima"**: lo que distingue una respuesta excelente de una correcta. No es la única solución válida: se acepta cualquier diseño coherente y justificado.

---

## 1. Análisis de negocio (1 punto)

**a) Problema principal.** RetailPlus decide la reposición de forma manual, con datos de ventas e inventario no integrados y basándose en históricos y experiencia. Consecuencia: **desajuste entre stock y demanda** por producto × tienda, que produce a la vez:

- **Roturas de stock** en tiendas con alta demanda → ventas perdidas y clientes insatisfechos.
- **Exceso de inventario** en otras → coste de almacenamiento, capital inmovilizado, obsolescencia y rebajas.

El sistema debe convertir datos integrados (TPV, e-commerce, inventario, ERP, proveedores, calendario) en **recomendaciones de reposición automáticas y anticipadas**.

**b) Tres KPIs** (definición + fórmula + frecuencia):

| KPI | Fórmula | Objetivo |
|---|---|---|
| **Tasa de rotura de stock (OOS rate)** | nº de pares producto-tienda-día con stock = 0 y demanda esperada > 0 / total de pares activos | ↓ (p. ej. de 6 % a < 3 %) |
| **Días de cobertura / rotación de inventario** | stock medio / venta media diaria (o coste de ventas / stock medio) | Cobertura dentro de banda objetivo por categoría; rotación ↑ |
| **Precisión de la previsión (WAPE)** | Σ\|real − previsto\| / Σ real, por producto-tienda-semana | ↓ (p. ej. < 25 %) |

Complementarios: ventas perdidas estimadas (€), coste de almacenamiento, % de recomendaciones aceptadas por compras, *fill rate* del proveedor.

**c) Decisiones que se automatizan o mejoran:**

- **Cuándo y cuánto pedir** por producto-tienda (punto de pedido y cantidad, respetando lote mínimo y *lead time* del proveedor).
- **Transferencias entre tiendas** (mover excedente de una tienda a otra con rotura prevista).
- **Asignación de stock entre tienda física y e-commerce.**
- **Preparación de campañas y promociones** (aprovisionamiento anticipado según calendario).
- **Detección de productos de baja rotación** → propuesta de liquidación o descatalogación.
- **Priorización de incidencias**: inconsistencias entre ventas y stock (mermas, robos, errores de inventario).

> **Para la nota máxima:** KPIs medibles con fórmula (no "mejorar el inventario"), equilibrio entre rotura y exceso (dos costes opuestos), y distinción entre decisiones automatizadas (pedido sugerido) y supervisadas (aprobación de compras por encima de un importe).

---

## 2. Procesamiento de datos (1 punto)

**a) Batch vs streaming.** Arquitectura **híbrida**, justificada por la latencia que necesita cada decisión:

| Dato | Modo | Justificación |
|---|---|---|
| Ventas TPV | **Batch diario** (cierre de caja) + *micro-batch* opcional | El enunciado pide ventas diarias; la previsión se recalcula a diario |
| Movimientos de inventario | **Streaming / micro-batch (cada 15 min)** | El requisito pide "mayor frecuencia": detectar stock bajo durante el día |
| Pedidos e-commerce | **Streaming** (eventos) | Consumen stock en tiempo real; afectan a la disponibilidad online |
| Devoluciones | Streaming o micro-batch | Reponen stock |
| ERP (productos, costes, compras) | Batch diario (CDC o extracción incremental) | Datos maestros que cambian poco |
| Calendario comercial y proveedores | Batch diario/semanal | Cambian poco; son contexto de la previsión |

No todo necesita streaming: la previsión de demanda es batch; las **alertas de stock bajo** son casi tiempo real.

**b) Transformaciones principales:**

1. **Normalización**: unificar códigos de producto (SKU), tienda y canal; tipos, fechas en UTC, unidades.
2. **Validación**: esquema, nulos, rangos (cantidades negativas solo en devoluciones), integridad referencial (SKU y tienda existen en el maestro).
3. **Deduplicación** por clave natural (ver c).
4. **Conciliación ventas ↔ stock**: stock_teórico = stock_inicial + entradas − ventas + devoluciones; comparar con el stock reportado → **inconsistencias** (mermas, errores).
5. **Agregación**: ventas por producto-tienda-día-canal; stock al cierre; ventas perdidas estimadas (días con stock 0).
6. **Features**: medias móviles 7/28 días, estacionalidad, promociones, festivos, *lead time* del proveedor.
7. **Cálculo de indicadores**: cobertura, rotación, stock de seguridad, punto de pedido.

**c) Duplicados y ventas anuladas:**

- **Duplicados**: clave idempotente `(tienda_id, terminal_id, ticket_id, linea)` en TPV y `order_id + line_id` en e-commerce. En Silver se aplica `MERGE`/*upsert* por esa clave (o `ROW_NUMBER()` quedándose con la última versión por `event_time`/`ingestion_time`). Reprocesar el mismo fichero no duplica.
- **Ventas anuladas / devoluciones**: no se borran; llegan como **eventos de anulación** que referencian el ticket original. Se modelan como movimiento con signo negativo (`tipo = ANULACION`) para conservar la trazabilidad. Las métricas de Gold usan venta neta = ventas − anulaciones − devoluciones. Las devoluciones de e-commerce suman al stock del almacén que las recibe.
- Anulaciones que llegan tarde (días después): ventana de reprocesado de los últimos N días en Gold (recalcular particiones afectadas).

> **Para la nota máxima:** justificar el modo por la latencia de la decisión, clave natural explícita para deduplicar, anulaciones como eventos (no borrado) y reprocesado de particiones tardías.

---

## 3. Almacenamiento y modelo de datos (1 punto)

**Arquitectura medallion** sobre un *data lake/lakehouse* (p. ej. S3/ADLS + Delta/Iceberg) con un *warehouse* para consumo (o el propio lakehouse).

**Modelo en estrella (Gold):**

```mermaid
erDiagram
    DIM_PRODUCTO ||--o{ FACT_VENTAS : ""
    DIM_TIENDA   ||--o{ FACT_VENTAS : ""
    DIM_FECHA    ||--o{ FACT_VENTAS : ""
    DIM_CANAL    ||--o{ FACT_VENTAS : ""
    DIM_PRODUCTO ||--o{ FACT_STOCK_DIARIO : ""
    DIM_TIENDA   ||--o{ FACT_STOCK_DIARIO : ""
    DIM_FECHA    ||--o{ FACT_STOCK_DIARIO : ""
    DIM_PROVEEDOR ||--o{ DIM_PRODUCTO : "suministra"
    DIM_PRODUCTO ||--o{ FACT_PREVISION : ""
    DIM_TIENDA   ||--o{ FACT_PREVISION : ""
    FACT_PREVISION ||--o{ FACT_RECOMENDACION : "origina"

    FACT_VENTAS {
        date fecha_id
        int producto_id
        int tienda_id
        int canal_id
        int unidades_netas
        decimal importe_neto
        int unidades_anuladas
    }
    FACT_STOCK_DIARIO {
        date fecha_id
        int producto_id
        int tienda_id
        int stock_cierre
        int entradas
        int salidas
        int stock_teorico
        int diferencia
    }
    FACT_PREVISION {
        date fecha_prevision
        date fecha_objetivo
        int producto_id
        int tienda_id
        float demanda_p50
        float demanda_p90
        string version_modelo
    }
    FACT_RECOMENDACION {
        string recomendacion_id
        int producto_id
        int tienda_id
        int cantidad
        string tipo
        string estado
        timestamp creada
        string version_modelo
    }
    DIM_PRODUCTO {
        int producto_id
        string sku
        string categoria
        int proveedor_id
        int lote_minimo
        decimal coste
    }
    DIM_TIENDA {
        int tienda_id
        string region
        string formato
        float superficie
    }
    DIM_PROVEEDOR {
        int proveedor_id
        int lead_time_dias
        float fill_rate
    }
```

- `DIM_PRODUCTO` como **SCD tipo 2** (coste y proveedor cambian; hay que analizar con el valor vigente en cada fecha).
- `FACT_STOCK_DIARIO` es una tabla *snapshot* periódica; `FACT_VENTAS`, transaccional agregada a día.

**Qué se guarda en cada capa:**

| Capa | Contenido | Retención |
|---|---|---|
| **Bronze (raw)** | Copia fiel e inmutable de cada fuente (ficheros TPV, eventos e-commerce, extracciones ERP), particionada por fecha de ingesta, con metadatos (origen, hora, lote) | 1–2 años (auditoría, reprocesado) |
| **Silver** | Datos limpios, validados, deduplicados y conformados (SKU y tienda unificados), anulaciones resueltas, stock teórico vs real | 2–3 años |
| **Gold** | Estrella anterior, agregados de demanda y cobertura, previsiones, recomendaciones y su resultado (aceptada / rechazada / efecto) | 3–5 años (histórico para entrenar y evaluar) |
| **Cuarentena** | Registros que no pasan validación, con motivo | Hasta su corrección + 90 días |

> **Para la nota máxima:** modelo dimensional explícito (hechos y dimensiones con granularidad), SCD en maestros, guardar **previsiones y recomendaciones con su versión de modelo** para poder evaluar el impacto, y justificar por qué Bronze es inmutable (trazabilidad, reprocesado).

---

## 4. Modelo o modelos de predicción (1 punto)

Dos modelos encadenados con un motor de decisión:

**Modelo 1 — Previsión de demanda**

- **Target**: unidades vendidas netas por producto-tienda-día para los próximos *h* días (h = *lead time* + periodo de revisión, p. ej. 14 días). Se predice la mediana y un cuantil alto (p90) para el stock de seguridad.
- **Features**: lags de ventas (1, 7, 14, 28 días), medias móviles, tendencia, día de la semana, mes, festivos, campañas y promociones (calendario comercial), precio y descuento, atributos del producto (categoría, ciclo de vida) y de la tienda (región, formato), ventas online de la zona y días con rotura (demanda censurada: si el stock fue 0, la venta observada infraestima la demanda).
- **Modelo**: *gradient boosting* global (LightGBM/XGBoost) entrenado sobre todos los pares producto-tienda. Es adecuado porque escala a miles de series, captura no linealidades y efectos de promoción, y admite pérdida cuantílica. **Baseline obligatoria**: media móvil estacional o *naive* semanal. Para productos con demanda intermitente: Croston/TSB.
- **Validación**: *backtesting* temporal (*rolling origin*), nunca split aleatorio. Métrica: WAPE y *bias*.

**Modelo 2 — Riesgo de rotura (clasificación)**

- **Target**: `rotura_en_h_dias` (1 si el stock llega a 0 antes de la próxima entrega).
- **Features**: stock actual, previsión de demanda (salida del modelo 1), *lead time* y *fill rate* del proveedor, pedidos en tránsito, variabilidad de la demanda.
- **Modelo**: regresión logística o *gradient boosting*, calibrado; prioriza alertas por probabilidad × margen.

**Motor de reposición (reglas sobre las predicciones):**

```
stock_seguridad = z(nivel_servicio) · σ_demanda · sqrt(lead_time)   (o p90 − p50)
punto_pedido    = demanda_prevista(lead_time) + stock_seguridad
si stock_disponible + en_tránsito < punto_pedido:
    cantidad = max(lote_minimo, objetivo_cobertura − stock − en_tránsito)
```

**Integración en el pipeline**: la previsión se ejecuta en **batch diario** tras construir Gold (paso del DAG `forecast`). Lee features de Gold, escribe `FACT_PREVISION` con `version_modelo` y fecha. El riesgo de rotura se **re-evalúa con cada micro-batch de stock** (15 min) usando la última previsión. El reentrenamiento es semanal o mensual, con registro de modelos (MLflow) y promoción solo si mejora a la baseline en *backtest*.

**Acción de negocio**: el motor genera `FACT_RECOMENDACION` (pedido o transferencia) y alertas priorizadas. Pedidos por debajo de un umbral de importe → envío automático al ERP. Por encima, o en productos nuevos o en promoción → aprobación del responsable de compras. Todo se registra (aceptada, modificada, rechazada) para medir el impacto y reentrenar.

> **Para la nota máxima:** target definido con horizonte y granularidad, demanda censurada por rotura, baseline + validación temporal, la predicción se convierte en una **decisión** (punto de pedido) y se registra la versión del modelo.

---

## 5. Automatización y fiabilidad (1 punto)

- **Planificación de tareas**: orquestador (Airflow/Dagster/Prefect). DAG diario `ingesta → validación → silver → gold → forecast → reposición → publicación` (p. ej. 02:00, tras el cierre de tiendas), **dependencias explícitas** y *sensors* que esperan los ficheros de TPV de todas las tiendas. Un DAG de micro-batch cada 15 min para stock y alertas.
- **Reintentos**: reintentos automáticos con *backoff* exponencial en tareas de ingesta y APIs (p. ej. 3 reintentos, 5 → 10 → 20 min). Tareas **idempotentes** (escritura por partición con `overwrite` o `MERGE`): reintentar no duplica.
- **Detección de errores**: *data quality checks* (Great Expectations, dbt tests): esquema, nulos, unicidad de claves, volumen esperado por tienda (alerta si una tienda envía un 50 % menos de lo habitual), frescura, conciliación ventas-stock. Si un control crítico falla, el DAG se detiene antes de publicar recomendaciones (**no se publican decisiones con datos malos**). Los registros inválidos van a cuarentena.
- **Recuperación de ejecuciones fallidas**: como Bronze es inmutable y las tareas son idempotentes y particionadas por fecha, basta con relanzar desde la tarea fallida o hacer **backfill** de las fechas afectadas. *Checkpoints* en el streaming para retomar el *offset*. Si la previsión del día falla, se usa la del día anterior (degradación controlada) y se avisa.
- **Monitorización**: métricas técnicas (duración, retraso, filas procesadas, fallos) en Prometheus/Grafana o la UI del orquestador; alertas a Slack o email al equipo de datos; SLA (recomendaciones publicadas antes de las 07:00). Métricas de negocio y modelo: WAPE diario, *drift* de features, % de recomendaciones aceptadas.

> **Para la nota máxima:** idempotencia + reprocesado por partición, *gates* de calidad que bloquean la publicación, SLA y degradación controlada.

---

## 6. Arquitectura y pipeline (3 puntos)

```mermaid
flowchart LR
    subgraph FUENTES[Fuentes]
        TPV[TPV 120 tiendas<br/>ventas]
        ECOM[E-commerce<br/>pedidos/devoluciones]
        INV[Inventario<br/>stock y movimientos]
        ERP[ERP<br/>productos, compras, costes]
        CAL[Calendario comercial]
        PROV[Proveedores<br/>lead time]
    end

    subgraph INGESTA
        BATCH[Ingesta batch diaria<br/>ficheros / CDC incremental]
        STREAM[Ingesta streaming<br/>Kafka / Event Hubs]
    end

    TPV --> BATCH
    ERP --> BATCH
    CAL --> BATCH
    PROV --> BATCH
    ECOM --> STREAM
    INV --> STREAM

    BATCH --> BRONZE[(Bronze / Raw<br/>inmutable, particionado)]
    STREAM --> BRONZE
    BRONZE --> DQ{Validación y calidad}
    DQ -- OK --> SILVER[(Silver<br/>limpio, deduplicado,<br/>anulaciones resueltas)]
    DQ -. KO .-> QUAR[(Cuarentena)]
    QUAR -. corrección .-> REPRO[Reprocesamiento]
    REPRO -.-> DQ
    SILVER --> GOLD[(Gold<br/>estrella ventas/stock,<br/>features, KPIs)]
    GOLD --> FC[Modelo previsión demanda<br/>batch diario]
    FC --> GOLD
    GOLD --> ENGINE[Motor de reposición<br/>punto de pedido + riesgo rotura]
    STREAM -- stock en casi tiempo real --> ENGINE
    ENGINE --> REC[(Recomendaciones<br/>y alertas)]
    REC --> API[API / publicación]
    API --> ERPOUT[ERP compras<br/>pedidos automáticos]
    API --> DASH[Dashboard compras y tienda]
    API --> NOTIF[Alertas<br/>email / app tienda]
    DASH --> FEED[Feedback: aceptada / rechazada]
    FEED --> GOLD

    ORQ[Orquestador Airflow] -.-> BATCH
    ORQ -.-> DQ
    ORQ -.-> SILVER
    ORQ -.-> GOLD
    ORQ -.-> FC
    ORQ -.-> ENGINE
    MON[Monitorización<br/>logs, métricas, SLA, drift] -.-> INGESTA
    MON -.-> DQ
    MON -.-> FC
    MON -.-> ENGINE
```

**Explicación de los componentes:**

| Componente | Qué hace | Tipo |
|---|---|---|
| **Fuentes** | Sistemas operacionales: TPV, e-commerce, inventario, ERP, calendario, proveedores | Origen |
| **Ingesta batch** | Extracción incremental diaria (ficheros de cierre de TPV, CDC del ERP); registra lote y hora | Batch |
| **Ingesta streaming** | Eventos de stock y pedidos online en un bus de mensajes (Kafka); desacopla productores y consumidores y permite reprocesar desde *offset* | Streaming |
| **Bronze / Raw** | Copia fiel e inmutable, particionada por fecha: trazabilidad y reprocesado (enfoque **ELT**: se carga primero y se transforma después) | Almacena |
| **Validación y calidad** | Esquema, nulos, unicidad, integridad referencial, volumen y frescura; separa los registros válidos de los de cuarentena | Transforma / controla |
| **Cuarentena + reprocesamiento** | Guarda los rechazados con su motivo; tras corregirlos se reinyectan sin duplicar | Almacena |
| **Silver** | Normaliza SKU y tiendas, deduplica, resuelve anulaciones, concilia ventas y stock | Transforma + almacena |
| **Gold** | Modelo en estrella, agregados de demanda y cobertura, features y KPIs | Transforma + almacena |
| **Modelo de previsión** | Predice demanda p50/p90 por producto-tienda; escribe en Gold con su versión | Lógica de negocio (batch) |
| **Motor de reposición** | Calcula stock de seguridad, punto de pedido, cantidad y riesgo de rotura; combina la previsión diaria con el stock casi en tiempo real | Lógica de negocio |
| **Recomendaciones y alertas** | Tabla de decisiones con estado y trazabilidad | Almacena |
| **API / publicación** | Expone las recomendaciones al ERP (pedidos automáticos), al dashboard y a las notificaciones | Serving |
| **Consumidores** | Compras (aprobación), responsables de tienda (alertas), ERP | Consumo |
| **Feedback** | Registra si la recomendación se aceptó; cierra el ciclo para evaluar y reentrenar | Datos de negocio |
| **Orquestador** | Planifica, gestiona dependencias, reintentos y *backfill* | Control |
| **Monitorización** | Métricas técnicas, calidad, SLA, *drift* y alertas al equipo | Control |

**Flujos:**

- **Datos**: fuentes → ingesta → Bronze → Silver → Gold → previsión → motor → recomendaciones → ERP y dashboard.
- **Control**: el orquestador dispara cada etapa en orden; los *gates* de calidad bloquean la publicación; reintentos y *backfill*; la monitorización alerta.
- **Negocio**: la venta y el stock se convierten en previsión, luego en punto de pedido, luego en recomendación o pedido automático, luego en decisión de compras, y finalmente en un efecto medido sobre los KPIs.

**ETL vs ELT**: se usa **ELT** hasta Silver (se carga el dato bruto y se transforma en el lakehouse, lo que conserva el original y permite reprocesar). Para fuentes con datos sensibles o mal formados puede haber una transformación ligera previa.

> **Para la nota máxima:** cumplir todos los elementos obligatorios, explicar qué hace cada caja (no solo nombres de tecnologías), separar batch y streaming, indicar qué almacena, transforma o decide, e incluir cuarentena, *feedback* y los tres flujos.

---

## 7. Impacto empresarial (2 puntos)

**Cómo demostrarlo: experimento controlado, no un antes/después ingenuo.**

1. **Línea base**: medir los KPIs de 3–6 meses antes del despliegue (tasa de rotura, días de cobertura, ventas perdidas, coste de almacenamiento, WAPE de la previsión manual), con los datos históricos de Gold.
2. **Piloto con grupo de control**: desplegar en un subconjunto de tiendas (p. ej. 30 de 120), emparejadas con tiendas de control similares (región, formato, ventas). Comparar la evolución de ambos grupos (**diferencias en diferencias**) para aislar el efecto del sistema de la estacionalidad o las campañas. Alternativa: A/B por categoría de producto.
3. **Métricas de impacto** (antes vs después, tratamiento vs control):
   - Tasa de rotura ↓ y **ventas perdidas recuperadas (€)** = unidades no vendidas por rotura × margen.
   - Días de cobertura ↓ y **capital liberado (€)** = reducción del stock medio × coste.
   - Coste de almacenamiento y mermas ↓.
   - Tiempo de los responsables dedicado a pedidos manuales ↓.
   - Precisión de la previsión (WAPE) frente a la previsión manual o *naive*.
4. **Significación**: intervalos de confianza o test estadístico sobre la diferencia; duración suficiente para incluir al menos un ciclo de campaña.
5. **ROI** = (ventas recuperadas × margen + ahorro de inventario − coste del sistema) / coste del sistema.

**Relación indicadores ↔ arquitectura:**

| Indicador de impacto | Componente que lo hace posible |
|---|---|
| Tasa de rotura, ventas perdidas | `FACT_STOCK_DIARIO` en Gold (días con stock 0) + streaming de inventario (detección intradía) + motor de reposición |
| Días de cobertura, capital inmovilizado | Gold (stock × coste de `DIM_PRODUCTO`, SCD2 para el coste vigente) |
| Precisión de la previsión | `FACT_PREVISION` versionada vs `FACT_VENTAS` real (*backtest* continuo) |
| % de recomendaciones aceptadas y su efecto | `FACT_RECOMENDACION` + *feedback* del dashboard |
| Fiabilidad (datos a tiempo, SLA) | Orquestador + monitorización |
| Comparación piloto vs control | `DIM_TIENDA` con un atributo `grupo_experimento`; Bronze inmutable permite reconstruir la línea base |

Sin almacenar **previsiones, recomendaciones y decisiones con su versión y fecha**, no se puede atribuir la mejora al sistema: por eso forman parte del modelo de datos.

> **Para la nota máxima:** grupo de control o diseño causal (no solo antes/después), traducción a € (ventas recuperadas, capital liberado, ROI) y vincular cada KPI con la tabla o el componente que lo produce.
