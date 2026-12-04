# Diagramas — Sistema autónomo de optimización de inventario (RetailPlus)

Notebook: [solucion_optimizacion_inventario.ipynb](solucion_optimizacion_inventario.ipynb)

<a id="inventario-p3"></a>

### Pregunta 3 — Modelo de datos

**Cómo se construye (diagrama entidad-relación, `erDiagram`):**

1. **Identificar las entidades** que pide el enunciado y convertir cada una en una tabla (en mayúsculas).
2. **Separar hechos y dimensiones**: los *hechos* registran sucesos medibles con fecha (ventas, operaciones, movimientos, previsiones, alertas); las *dimensiones* describen el contexto (producto, tienda, cliente, hospital…).
3. **Dibujar las relaciones con su cardinalidad** (notación *crow's foot*):
   - `||--o{` → uno a muchos (una tienda tiene **0..N** ventas).
   - `||--o|` → uno a cero-o-uno (una alerta puede acabar en **como mucho un** caso).
   - `}o--o{` → muchos a muchos (se resuelve con una tabla intermedia en el modelo físico).
   - El texto tras `:` es el verbo de la relación (`tiene`, `origina`…); `""` = sin etiqueta.
4. **Añadir los atributos clave** dentro de `{ }` (`tipo nombre`, uno por línea): identificador, fecha/hora del evento, medidas y claves foráneas.
5. **Incluir las tablas de decisión** (previsiones, scores, recomendaciones, alertas) **con versión de modelo**: son las que permiten medir el impacto (pregunta 7).

**En este caso:** estrella con dos hechos centrales, `FACT_VENTAS` (transaccional diario) y `FACT_STOCK_DIARIO` (*snapshot*), sobre las dimensiones producto, tienda, fecha y canal. `DIM_PRODUCTO` es SCD2 (coste y proveedor cambian). `FACT_PREVISION → FACT_RECOMENDACION` guarda qué predijo el modelo y qué se recomendó, para evaluar después.

**Diagrama:**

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

**Código Mermaid (sin renderizar):** cópialo en [mermaid.live](https://mermaid.live) o en un bloque ` ```mermaid ` de cualquier `.md` para editarlo.

```text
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

<a id="inventario-p6"></a>

### Pregunta 6 — Arquitectura y pipeline

**Cómo se construye (diagrama de flujo, `flowchart LR`):**

Se lee **de izquierda a derecha** siguiendo el dato, de la fuente al consumidor. Convenciones usadas:

| Elemento | Notación Mermaid | Significado |
|---|---|---|
| Proceso | `A[texto]` | Componente que transforma o calcula |
| Almacenamiento | `A[(texto)]` (cilindro) | Capa que **guarda datos** (Bronze, Silver, Gold, cuarentena, resultados) |
| Decisión / control de calidad | `A{texto}` (rombo) | Punto donde el dato se acepta o se rechaza |
| Agrupación | `subgraph … end` | Bloque lógico (fuentes, ingesta) |
| Flecha continua | `-->` | **Flujo de datos** |
| Flecha discontinua | `-.->` | **Flujo de control** (orquestador, monitorización) o de error (cuarentena, reproceso) |
| Etiqueta en flecha | `-- OK -->`, `-. KO .->` | Condición del paso |

**Pasos de construcción** (los mismos para cualquier caso; es el esquema de `REQUISITOS OBLIGATORIOS.pdf` adaptado):

1. **Fuentes** en un `subgraph`, una caja por sistema del enunciado.
2. **Ingesta separada en batch y streaming** según la latencia que necesita cada fuente (pregunta 2).
3. **Raw / Bronze** (cilindro): copia inmutable de todo lo ingerido → trazabilidad y reprocesado.
4. **Validación y calidad** (rombo) con salida `KO` a **cuarentena** y bucle de **reprocesamiento**.
5. **Silver** (limpio, deduplicado, integrado) y **Gold** (modelo analítico / features / KPIs).
6. **Motor de decisión**: modelo(s) de predicción + reglas → la lógica de negocio del caso.
7. **Resultados y serving**: tabla de decisiones/alertas, API, dashboards → **consumidores**.
8. **Feedback** del consumidor de vuelta a Gold (cierra el ciclo y permite medir impacto y reentrenar).
9. **Plano de control** con flechas discontinuas: **orquestador** sobre las etapas batch y **monitorización** sobre ingesta, calidad y modelos.

**En este caso:** TPV, ERP, calendario y proveedores entran en **batch**; inventario y e-commerce en **streaming** (stock intradía). El motor de reposición recibe dos entradas: la previsión diaria desde Gold y el stock casi en tiempo real desde la ingesta streaming. Los consumidores son el ERP (pedido automático), el dashboard de compras/tienda y las alertas.

**Diagrama:**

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

**Código Mermaid (sin renderizar):** cópialo en [mermaid.live](https://mermaid.live) o en un bloque ` ```mermaid ` de cualquier `.md` para editarlo.

```text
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
