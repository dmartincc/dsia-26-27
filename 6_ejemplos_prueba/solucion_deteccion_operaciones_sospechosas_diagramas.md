# Diagramas — Sistema autónomo de detección de operaciones sospechosas (FinBank)

Notebook: [solucion_deteccion_operaciones_sospechosas.ipynb](solucion_deteccion_operaciones_sospechosas.ipynb)

<a id="fraude-p3"></a>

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

**En este caso:** `OPERACION` es el hecho central; `CLIENTE`–`DISPOSITIVO` es N:M (un cliente usa varios dispositivos y un dispositivo puede compartirse), resuelto con `CLIENTE_DISPOSITIVO`. `SCORE` guarda score, reglas disparadas y versiones (auditoría); `ALERTA → CASO_FRAUDE` es la **etiqueta** para entrenar y medir precisión.

**Diagrama:**

```mermaid
erDiagram
    CLIENTE ||--o{ CUENTA : tiene
    CLIENTE ||--o{ TARJETA : tiene
    CLIENTE ||--o{ CLIENTE_DISPOSITIVO : usa
    DISPOSITIVO ||--o{ CLIENTE_DISPOSITIVO : ""
    CUENTA ||--o{ OPERACION : origina
    TARJETA ||--o{ OPERACION : origina
    DISPOSITIVO ||--o{ OPERACION : "desde"
    DISPOSITIVO ||--o{ EVENTO_LOGIN : ""
    CLIENTE ||--o{ EVENTO_LOGIN : ""
    OPERACION ||--o{ SCORE : "puntuada por"
    OPERACION ||--o{ ALERTA : genera
    ALERTA ||--o| CASO_FRAUDE : "confirmada como"
    CASO_FRAUDE }o--o{ OPERACION : "incluye"

    CLIENTE {
        string cliente_id_pseudo
        string segmento
        date alta
        string pais_residencia
    }
    OPERACION {
        string operacion_id
        timestamp event_time
        string tipo
        decimal importe
        string moneda
        string comercio_mcc
        string pais
        string device_id
        string ip_hash
        float lat
        float lon
    }
    DISPOSITIVO {
        string device_id
        string tipo
        string so
        bool emulador
        timestamp primera_vez
    }
    SCORE {
        string operacion_id
        float score_modelo
        string reglas_disparadas
        string version_modelo
        string version_reglas
        timestamp scored_at
    }
    ALERTA {
        string alerta_id
        string operacion_id
        int prioridad
        string estado
        string analista
        string decision
        timestamp creada
        timestamp resuelta
    }
    CASO_FRAUDE {
        string caso_id
        string tipologia
        decimal importe_perdido
        decimal importe_recuperado
        timestamp confirmado
    }
```

**Código Mermaid (sin renderizar):** cópialo en [mermaid.live](https://mermaid.live) o en un bloque ` ```mermaid ` de cualquier `.md` para editarlo.

```text
erDiagram
    CLIENTE ||--o{ CUENTA : tiene
    CLIENTE ||--o{ TARJETA : tiene
    CLIENTE ||--o{ CLIENTE_DISPOSITIVO : usa
    DISPOSITIVO ||--o{ CLIENTE_DISPOSITIVO : ""
    CUENTA ||--o{ OPERACION : origina
    TARJETA ||--o{ OPERACION : origina
    DISPOSITIVO ||--o{ OPERACION : "desde"
    DISPOSITIVO ||--o{ EVENTO_LOGIN : ""
    CLIENTE ||--o{ EVENTO_LOGIN : ""
    OPERACION ||--o{ SCORE : "puntuada por"
    OPERACION ||--o{ ALERTA : genera
    ALERTA ||--o| CASO_FRAUDE : "confirmada como"
    CASO_FRAUDE }o--o{ OPERACION : "incluye"

    CLIENTE {
        string cliente_id_pseudo
        string segmento
        date alta
        string pais_residencia
    }
    OPERACION {
        string operacion_id
        timestamp event_time
        string tipo
        decimal importe
        string moneda
        string comercio_mcc
        string pais
        string device_id
        string ip_hash
        float lat
        float lon
    }
    DISPOSITIVO {
        string device_id
        string tipo
        string so
        bool emulador
        timestamp primera_vez
    }
    SCORE {
        string operacion_id
        float score_modelo
        string reglas_disparadas
        string version_modelo
        string version_reglas
        timestamp scored_at
    }
    ALERTA {
        string alerta_id
        string operacion_id
        int prioridad
        string estado
        string analista
        string decision
        timestamp creada
        timestamp resuelta
    }
    CASO_FRAUDE {
        string caso_id
        string tipologia
        decimal importe_perdido
        decimal importe_recuperado
        timestamp confirmado
    }
```

<a id="fraude-p6"></a>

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

**En este caso:** hay **dos caminos**. El de **tiempo real** (bus de eventos → procesador streaming → enriquecimiento con el *feature store* online → reglas + modelo → combinador → respuesta/alertas) decide en milisegundos. El **batch** (Bronze → Silver → Gold → *feature store* offline → reentrenamiento) mantiene perfiles y modelos. Ambos comparten las definiciones de features. El analista (herramienta de casos) es el humano en el bucle y genera las etiquetas.

**Diagrama:**

```mermaid
flowchart LR
    subgraph FUENTES[Fuentes]
        CORE[Core bancario<br/>transferencias]
        CARD[Tarjetas<br/>pagos/retiradas]
        AUTH[Autenticación<br/>logins]
        DEV[Dispositivos]
        GEO[Geolocalización]
        CRM[CRM clientes]
        HIST[Histórico antifraude<br/>casos y alertas]
    end

    CORE --> BUS
    CARD --> BUS
    AUTH --> BUS
    DEV --> BUS
    GEO --> BUS
    BUS[Bus de eventos<br/>Kafka, particionado por cliente]
    CRM --> BATCHIN[Ingesta batch / CDC]
    HIST --> BATCHIN

    BUS --> RAW[(Bronze / Raw<br/>eventos inmutables)]
    BATCHIN --> RAW
    BUS --> SP[Procesador streaming<br/>Flink: dedup, watermark,<br/>features de ventana]
    SP -. inválidos .-> DLQ[(Dead-letter / cuarentena)]
    DLQ -. reproceso .-> SP
    FSON[(Feature store online<br/>Redis: perfil cliente/dispositivo)] --> ENR
    SP --> ENR[Enriquecimiento<br/>cliente, dispositivo, geo]
    ENR --> RULES[Motor de reglas<br/>versionado]
    ENR --> MODEL[Servicio de scoring<br/>GBM + anomalías]
    RULES --> DEC[Combinador de riesgo<br/>score + reglas → acción]
    MODEL --> DEC
    DEC --> ACT[Respuesta a la operación<br/>aprobar / SCA / retener]
    DEC --> ALERTQ[Cola de alertas priorizadas]
    ALERTQ --> CASE[Herramienta de casos<br/>analistas antifraude]
    CASE --> LABELS[(Decisiones y casos<br/>confirmados)]

    RAW --> SILVER[(Silver<br/>operaciones limpias<br/>y enriquecidas)]
    DEC --> SILVER
    SILVER --> GOLD[(Gold<br/>perfiles, KPIs,<br/>dataset de entrenamiento)]
    LABELS --> GOLD
    GOLD --> FSOFF[(Feature store offline)]
    FSOFF --> TRAIN[Reentrenamiento batch<br/>+ registro MLflow]
    TRAIN --> MODEL
    GOLD --> FSON
    GOLD --> DASH[Dashboards KPIs<br/>fraude, FP, latencia]

    ORQ[Orquestador Airflow<br/>perfiles, training, KPIs, retención] -.-> BATCHIN
    ORQ -.-> SILVER
    ORQ -.-> GOLD
    ORQ -.-> TRAIN
    MON[Monitorización<br/>latencia p99, lag, drift,<br/>calidad, seguridad] -.-> BUS
    MON -.-> SP
    MON -.-> MODEL
    MON -.-> DEC
```

**Código Mermaid (sin renderizar):** cópialo en [mermaid.live](https://mermaid.live) o en un bloque ` ```mermaid ` de cualquier `.md` para editarlo.

```text
flowchart LR
    subgraph FUENTES[Fuentes]
        CORE[Core bancario<br/>transferencias]
        CARD[Tarjetas<br/>pagos/retiradas]
        AUTH[Autenticación<br/>logins]
        DEV[Dispositivos]
        GEO[Geolocalización]
        CRM[CRM clientes]
        HIST[Histórico antifraude<br/>casos y alertas]
    end

    CORE --> BUS
    CARD --> BUS
    AUTH --> BUS
    DEV --> BUS
    GEO --> BUS
    BUS[Bus de eventos<br/>Kafka, particionado por cliente]
    CRM --> BATCHIN[Ingesta batch / CDC]
    HIST --> BATCHIN

    BUS --> RAW[(Bronze / Raw<br/>eventos inmutables)]
    BATCHIN --> RAW
    BUS --> SP[Procesador streaming<br/>Flink: dedup, watermark,<br/>features de ventana]
    SP -. inválidos .-> DLQ[(Dead-letter / cuarentena)]
    DLQ -. reproceso .-> SP
    FSON[(Feature store online<br/>Redis: perfil cliente/dispositivo)] --> ENR
    SP --> ENR[Enriquecimiento<br/>cliente, dispositivo, geo]
    ENR --> RULES[Motor de reglas<br/>versionado]
    ENR --> MODEL[Servicio de scoring<br/>GBM + anomalías]
    RULES --> DEC[Combinador de riesgo<br/>score + reglas → acción]
    MODEL --> DEC
    DEC --> ACT[Respuesta a la operación<br/>aprobar / SCA / retener]
    DEC --> ALERTQ[Cola de alertas priorizadas]
    ALERTQ --> CASE[Herramienta de casos<br/>analistas antifraude]
    CASE --> LABELS[(Decisiones y casos<br/>confirmados)]

    RAW --> SILVER[(Silver<br/>operaciones limpias<br/>y enriquecidas)]
    DEC --> SILVER
    SILVER --> GOLD[(Gold<br/>perfiles, KPIs,<br/>dataset de entrenamiento)]
    LABELS --> GOLD
    GOLD --> FSOFF[(Feature store offline)]
    FSOFF --> TRAIN[Reentrenamiento batch<br/>+ registro MLflow]
    TRAIN --> MODEL
    GOLD --> FSON
    GOLD --> DASH[Dashboards KPIs<br/>fraude, FP, latencia]

    ORQ[Orquestador Airflow<br/>perfiles, training, KPIs, retención] -.-> BATCHIN
    ORQ -.-> SILVER
    ORQ -.-> GOLD
    ORQ -.-> TRAIN
    MON[Monitorización<br/>latencia p99, lag, drift,<br/>calidad, seguridad] -.-> BUS
    MON -.-> SP
    MON -.-> MODEL
    MON -.-> DEC
```
