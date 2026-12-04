# Solución — Sistema autónomo de detección de operaciones sospechosas (FinBank)

> Solución modelo. Cada apartado termina con **"Para la nota máxima"**: lo que distingue una respuesta excelente de una correcta. Se acepta cualquier diseño coherente y justificado.
>
> **Nota para el profesor:** la pregunta 7 del enunciado dice "reduce las roturas de stock" (texto copiado del caso de inventario). Aquí se responde en términos del caso: **reduce las pérdidas por fraude y mejora la eficiencia del equipo antifraude**. Conviene corregir el enunciado.

---

## 1. Análisis de negocio (1 punto)

**a) Problema de negocio.** FinBank sufre un aumento de fraude que su sistema de **reglas estáticas** no detecta (nuevos patrones), con alertas **tardías** (el dinero ya ha salido), **muchos falsos positivos** (carga para los analistas y fricción para clientes legítimos) y datos dispersos que obligan a consultas manuales. El sistema debe **detectar y priorizar operaciones sospechosas en casi tiempo real**, integrando todas las fuentes, para **minimizar las pérdidas por fraude sin degradar la experiencia del cliente**. Debe respetar la supervisión humana en las decisiones de alto impacto (no bloquear solo por una anomalía estadística).

**b) Tres KPIs:**

| KPI | Fórmula | Objetivo |
|---|---|---|
| **Tasa de detección (recall) ponderada por importe** | € de fraude detectado antes de liquidarse / € de fraude total confirmado | ↑ |
| **Precisión de las alertas / tasa de falsos positivos** | alertas confirmadas como fraude / alertas generadas (o FP por cada fraude detectado) | ↑ precisión, ↓ FP |
| **Tiempo de detección (latencia)** | p95 del tiempo entre la operación y la alerta (y hasta la resolución del analista) | p95 < 2 s en el *scoring*; resolución < 30 min |

Complementarios: pérdidas netas por fraude (€ / mes, o en puntos básicos del volumen), % de clientes legítimos afectados (fricción), carga de alertas por analista.

**c) Coste de falsos positivos y falsos negativos:**

- **Falso negativo (fraude no detectado)**: pérdida directa del importe (más el reembolso al cliente si procede), costes de investigación y *chargebacks*, daño reputacional, riesgo regulatorio (PSD2, prevención del blanqueo) y pérdida de confianza del cliente afectado.
- **Falso positivo (operación legítima marcada)**: fricción para el cliente (pago rechazado o retenido, llamada de verificación) que lleva a abandono, uso de otra tarjeta y *churn*; coste operativo del analista que revisa la alerta; saturación del equipo, que hace más lento revisar el fraude real.
- **Asimetría**: un FN suele costar mucho más por caso que un FP, pero los FP son muchísimo más numerosos. El umbral se fija **minimizando el coste esperado**: `coste = Σ FN·importe + Σ FP·(coste de revisión + coste de fricción)`, no maximizando la accuracy (con clases muy desbalanceadas la accuracy no sirve).

> **Para la nota máxima:** costes cuantificados y asimétricos, umbral por coste esperado, y mención del desbalanceo y de la experiencia del cliente.

---

## 2. Procesamiento de datos (1 punto)

**a) Batch, streaming o híbrido → arquitectura híbrida (tipo Lambda/Kappa):**

- **Streaming** (milisegundos a segundos): operaciones del core bancario y de tarjetas, eventos de login y autenticación, eventos de dispositivo. La alerta debe llegar **antes de que se liquide** la operación o lo antes posible después.
- **Batch** (diario u horario): CRM, histórico antifraude, recálculo de perfiles de comportamiento de cada cliente (gasto medio, comercios habituales, países), reentrenamiento de modelos, informes y KPIs.
- La combinación es necesaria: el *scoring* en tiempo real **consulta features que se calculan en batch** (perfil histórico) y features **de ventana** que se calculan en streaming (nº de operaciones en los últimos 10 min).

**b) Enriquecimiento de una operación con información del cliente:**

1. El evento llega con `cliente_id`, `tarjeta_id`, `device_id`, importe, comercio, país e IP.
2. El procesador de streaming (Flink / Spark Structured Streaming / Kafka Streams) hace un **lookup en un *feature store* online** (Redis/Cassandra) por `cliente_id` y `device_id`, de latencia baja:
   - Perfil batch: antigüedad del cliente, segmento, gasto medio y desviación por categoría, países y comercios habituales, nº de fraudes previos.
   - Features de ventana en streaming: nº de operaciones e importe en los últimos 5 min / 1 h / 24 h, nº de comercios distintos, cambio de dispositivo, login reciente desde otra IP o país.
   - Dispositivo y geolocalización: dispositivo nuevo, emulador o *root*, distancia y velocidad imposible respecto a la operación anterior.
3. El evento enriquecido pasa al motor de reglas y al modelo, y se guarda en Silver para auditoría.
4. Si el *lookup* falla o tarda (*timeout*), se puntúa con las features disponibles y se marca `enriquecimiento_parcial` (no se bloquea el flujo).

**c) Duplicados y eventos fuera de orden:**

- **Duplicados**: cada operación tiene un ID único (`operacion_id`, o `hash(tarjeta, importe, comercio, timestamp)` si la fuente no lo da). Ingesta *at-least-once* + **deduplicación por clave** con estado en el procesador (ventana de deduplicación de N horas) y **escritura idempotente** (`MERGE`/*upsert*) en Silver. Productor idempotente y transacciones en Kafka para *exactly-once* cuando sea posible.
- **Fuera de orden**: se trabaja en **tiempo de evento** (`event_time`), no de llegada, con **watermarks** (p. ej. se aceptan hasta 5 min de retraso para las ventanas de velocidad). Los eventos que llegan más tarde que el watermark van a una ruta de "tardíos": se guardan y se recalculan las features y las alertas afectadas en el batch siguiente. La secuencia del cliente se ordena por `event_time` antes de calcular velocidad o distancia.

> **Para la nota máxima:** justificar el híbrido por la latencia, *feature store* online/offline, tiempo de evento + watermark, idempotencia y degradación si el enriquecimiento falla.

---

## 3. Modelo de datos y almacenamiento (1 punto)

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

- **Operaciones** y **logins**: hechos transaccionales (*append-only*), particionados por fecha.
- **Score**: guarda la salida del modelo y de las reglas **con su versión** para poder auditar cada decisión.
- **Alerta → Caso confirmado**: es la **etiqueta** para entrenar (fraude / no fraude) y para medir la precisión.
- Dimensiones (cliente, dispositivo) como SCD2 para saber cómo eran en el momento de la operación.

**Qué se almacena y cuánto tiempo** (según las políticas de la entidad y la normativa):

| Dato | Retención orientativa | Motivo |
|---|---|---|
| Operaciones y alertas, decisiones, casos | **≥ 10 años** (prevención del blanqueo: Ley 10/2010 exige conservar la documentación 10 años) | Regulatorio, auditoría, reclamaciones |
| Scores, versiones de modelos y reglas, logs de decisión | Igual que la operación a la que se refieren | Explicabilidad y auditoría de decisiones automatizadas |
| Eventos de login y dispositivo en bruto | 1–2 años en caliente y archivo frío después, según la política | Investigación de fraude, minimización |
| Features online (*feature store*) | Ventanas cortas (horas o días), TTL | Solo para el *scoring* |
| Datos personales del CRM | Mientras dure la relación + plazo legal; pseudonimizados en analítica | RGPD (minimización y limitación del plazo) |

**Seguridad**: pseudonimización de identificadores en analítica, cifrado en reposo y en tránsito, *tokenización* de PAN (PCI-DSS), control de acceso por rol (los analistas ven el detalle y los científicos de datos ven datos pseudonimizados), y logs de acceso.

> **Para la nota máxima:** relaciones claras (cliente-dispositivo es N:M), alertas y casos como etiquetas, versionado de score y reglas, y retención justificada por la normativa (10 años para prevención del blanqueo, RGPD, PCI-DSS).

---

## 4. Modelo o modelos de predicción (1 punto)

**Enfoque en capas**: reglas + modelo supervisado + detección de anomalías, combinados en un score de riesgo.

**Modelo principal — clasificación supervisada de fraude**

- **Target**: `es_fraude` (1 si la operación pertenece a un caso de fraude confirmado; 0 si no hay caso tras un periodo de maduración de la etiqueta, p. ej. 60–90 días para *chargebacks*).
- **Features**:
  - Operación: importe, tipo, canal, MCC del comercio, país, hora, moneda.
  - Comportamiento: importe vs media y desviación del cliente (z-score), comercio o país nuevo para el cliente, velocidad (nº de operaciones e importe en 5 min / 1 h / 24 h).
  - Dispositivo y sesión: dispositivo nuevo, emulador, IP de riesgo o VPN, login reciente fallido, cambio de contraseña o de teléfono reciente.
  - Geolocalización: distancia y velocidad imposible respecto a la operación anterior.
  - Cliente: antigüedad, segmento, fraudes previos.
  - Red: comercio o dispositivo asociado a fraudes recientes de otros clientes.
- **Modelo**: *gradient boosting* (LightGBM/XGBoost). Adecuado porque funciona muy bien con datos tabulares heterogéneos, maneja no linealidades e interacciones, es rápido en inferencia (ms) y es explicable con SHAP (necesario para el analista y para la normativa). Desbalanceo: ponderación de clases o *undersampling* de negativos; métrica **PR-AUC** y recall a una precisión fija (no accuracy).
- **Validación**: split **temporal** (entrenar con meses anteriores y probar con el siguiente), respetando la maduración de la etiqueta.

**Modelo complementario — anomalías (no supervisado)**: Isolation Forest o *autoencoder* sobre el comportamiento del cliente, para **patrones nuevos** que aún no tienen etiqueta (es justamente lo que fallaba con las reglas estáticas).

**Motor de reglas**: reglas de negocio y regulatorias (listas negras, países sancionados, límites), versionadas y editables por el equipo antifraude sin desplegar código.

**Integración en el pipeline**: el modelo se sirve como **servicio de *scoring* online** (API o embebido en el procesador de streaming) justo después del enriquecimiento. Lee features del *feature store* online y escribe `SCORE` (score, reglas disparadas, versiones, explicación SHAP top-3) en un *topic* y en Silver/Gold. El entrenamiento es batch (semanal o mensual) con features del *feature store* offline (las mismas definiciones, para evitar *training-serving skew*), registro en MLflow, despliegue *champion/challenger* o *shadow mode* antes de sustituir el modelo.

**Acción de negocio** (con supervisión humana):

| Score / reglas | Acción |
|---|---|
| Bajo | Aprobar (sin fricción) |
| Medio | Autenticación reforzada (SCA, OTP, confirmación en la app), no bloqueo |
| Alto | **Alerta priorizada** a la cola del analista (prioridad = probabilidad × importe) con explicación; retención temporal solo si lo permite la política |
| Regla crítica (lista negra, sanciones) | Bloqueo según la política de la entidad, con revisión humana |

La decisión del analista (fraude / legítima) se registra en `ALERTA`/`CASO_FRAUDE` y **realimenta el entrenamiento**.

> **Para la nota máxima:** target con maduración de etiqueta, features de comportamiento y velocidad, métricas para desbalanceo, validación temporal, mismo *feature store* en entrenamiento y servicio, explicabilidad y acciones graduadas con un humano en el bucle.

---

## 5. Automatización y fiabilidad (1 punto)

- **Procesamiento continuo**: bus de eventos (Kafka) con varias réplicas y particionado por `cliente_id` (mantiene el orden por cliente); procesadores de streaming desplegados en Kubernetes con autoescalado según el *lag*. El orquestador (Airflow) gestiona solo la parte batch: perfiles, reentrenamiento, KPIs y retención.
- **Recuperación ante fallos**: *checkpoints* del estado del streaming y *offsets* confirmados solo tras procesar, de modo que al reiniciar se retoma sin pérdida. Topic de *dead-letter* para eventos que no se pueden procesar. Bronze inmutable para hacer *replay*. Si cae el modelo, **fallback a las reglas** (degradación controlada, nunca "aprobar todo sin mirar"). Despliegue multi-zona.
- **Control de duplicados**: productor idempotente, deduplicación con estado por `operacion_id` y escritura idempotente (`MERGE`). Las alertas se generan con una clave determinista (`alerta_id = f(operacion_id, version_reglas)`) para no duplicarlas.
- **Monitorización de latencia**: métricas de extremo a extremo (operación → score → alerta) en p50 y p95/p99, *lag* del consumidor de Kafka, tiempo de *lookup* del *feature store*; SLA (p. ej. p99 < 300 ms en el *scoring*) con alertas en Grafana o PagerDuty. También se monitoriza el modelo: distribución del score, tasa de alertas por hora, *drift* de features y precisión semanal con las etiquetas maduras.
- **Seguridad y trazabilidad**: cifrado, gestión de secretos (Vault/KMS), RBAC y mínimo privilegio, pseudonimización, logs de acceso inmutables. **Linaje completo**: cada alerta guarda el `operacion_id`, las features usadas, la versión de modelo y reglas, el score, la explicación, la decisión del analista y las marcas de tiempo, de modo que cada decisión es reproducible y auditable.

> **Para la nota máxima:** *exactly-once* o idempotencia de extremo a extremo, *fallback* a reglas, SLA de latencia medidos en p99, monitorización del modelo además de la infraestructura, y linaje por decisión.

---

## 6. Arquitectura y pipeline (3 puntos)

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

**Explicación de los componentes:**

| Componente | Función | Tipo |
|---|---|---|
| **Fuentes** | Core, tarjetas, autenticación, dispositivos y geolocalización (eventos); CRM e histórico (maestros y etiquetas) | Origen |
| **Bus de eventos (Kafka)** | Recibe operaciones en continuo, desacopla, conserva el orden por cliente y permite *replay* | Streaming / almacena temporalmente |
| **Ingesta batch / CDC** | Carga incremental del CRM y del histórico antifraude | Batch |
| **Bronze / Raw** | Copia inmutable de todos los eventos para auditoría, *replay* y reentrenamiento | Almacena |
| **Procesador streaming** | Deduplicación, tiempo de evento y watermark, features de ventana (velocidad) | Streaming, transforma |
| **Dead-letter / cuarentena** | Eventos mal formados o tardíos, para revisión y reproceso | Almacena |
| **Feature store online** | Perfil del cliente y del dispositivo con latencia de ms, alimentado desde Gold | Almacena / sirve |
| **Enriquecimiento** | Une la operación con el perfil, el dispositivo y la geolocalización | Transforma |
| **Motor de reglas** | Reglas regulatorias y de negocio versionadas, editables por el equipo antifraude | Lógica de negocio |
| **Servicio de scoring** | Modelo supervisado + anomalías, explicación SHAP | Lógica de negocio |
| **Combinador de riesgo** | Traduce score + reglas en una acción graduada según la política (humano en el bucle para alto impacto) | Lógica de negocio |
| **Respuesta / cola de alertas** | Acción inmediata sobre la operación y alertas priorizadas por riesgo × importe | Serving |
| **Herramienta de casos** | Los analistas revisan, deciden y documentan; genera las etiquetas | Consumo + feedback |
| **Silver / Gold** | Operaciones limpias y enriquecidas; perfiles, KPIs y datasets de entrenamiento | Transforma + almacena |
| **Feature store offline + reentrenamiento** | Mismas features que en servicio; entrenamiento periódico, registro y despliegue controlado | Batch, lógica |
| **Dashboards** | KPIs de fraude, FP, latencia y carga de analistas para la dirección y el equipo | Consumo |
| **Orquestador** | Planifica la parte batch (perfiles, entrenamiento, KPIs, retención) con dependencias y reintentos | Control |
| **Monitorización** | Latencia, *lag*, errores, *drift*, calidad, accesos | Control |

**Flujos:**

- **Datos**: eventos → bus → (Bronze y procesador) → enriquecimiento → score → Silver/Gold → *feature store*.
- **Control**: el streaming es continuo con *checkpoints*; el orquestador gestiona el batch; *dead-letter*, *fallback* a reglas, reintentos y alertas de monitorización.
- **Negocio**: operación → riesgo → acción graduada (aprobar / SCA / alerta) → decisión del analista → etiqueta → mejor modelo → menos fraude y menos FP.

**ETL vs ELT**: el camino en tiempo real es **ETL en streaming** (se transforma y enriquece antes de decidir, porque la latencia manda); el camino analítico es **ELT** (raw primero y transformación en el lakehouse para reprocesar y entrenar).

> **Para la nota máxima:** todos los elementos obligatorios presentes y explicados, separación clara entre el camino de tiempo real y el batch, *feature store* compartido, humano en el bucle y ciclo de *feedback* de etiquetas.

---

## 7. Impacto empresarial (2 puntos)

*(El enunciado dice "roturas de stock": se interpreta como **reducción de pérdidas por fraude y mejora de la eficiencia antifraude**.)*

**Cómo demostrarlo:**

1. **Línea base** (3–6 meses previos, desde Bronze/Gold): pérdidas por fraude (€ y en puntos básicos del volumen), recall ponderado por importe, tasa de FP, tiempo de detección, alertas por analista y día, % de clientes legítimos con fricción.
2. **Despliegue en *shadow mode***: el nuevo sistema puntúa en paralelo sin actuar. Se compara, sobre las mismas operaciones y con las etiquetas maduras, **cuánto fraude habría detectado y con cuántos FP** frente a las reglas actuales: una comparación justa sin riesgo.
3. **A/B controlado** (*champion/challenger*): un % de tráfico (aleatorizado por cliente) usa el nuevo sistema y el resto el antiguo. Se compara la pérdida por fraude por cada 1.000 € procesados, la tasa de FP y la fricción del cliente. Test estadístico sobre la diferencia y duración suficiente (la etiqueta tarda semanas en madurar).
4. **Traducción a €**: ahorro = fraude evitado adicional − (coste incremental de FP: revisión + fricción y abandono) − coste del sistema → **ROI**. Eficiencia: horas de analista ahorradas por la priorización (más fraude confirmado por alerta revisada).
5. **Seguimiento continuo**: dashboard mensual de los KPIs y del *drift*; si la precisión cae, se reentrena o se ajusta el umbral.

**Relación indicadores ↔ arquitectura:**

| Indicador de impacto | Componente que lo hace posible |
|---|---|
| Pérdidas por fraude, recall por importe | `CASO_FRAUDE` (importe perdido y recuperado) unido a `OPERACION` y `SCORE` en Gold |
| Tasa de FP, precisión de alertas | `ALERTA.decision` (herramienta de casos) vs `SCORE` |
| Tiempo de detección | Marcas de tiempo `event_time` → `scored_at` → `alerta.creada` → `resuelta` + monitorización de latencia |
| Fricción del cliente | Acciones del combinador (SCA, retenciones) registradas en Silver, más el abandono posterior |
| Comparación shadow / A/B | `SCORE.version_modelo` y `version_reglas` (permite comparar *champion* vs *challenger* sobre la misma operación) |
| Eficiencia de los analistas | Herramienta de casos (tiempo por alerta, alertas por analista) |
| Fiabilidad y cumplimiento | Monitorización, linaje y retención regulatoria |

> **Para la nota máxima:** evaluación causal (shadow + A/B), métricas en € con el coste de FP incluido, y vincular cada KPI con la tabla o el componente concreto que lo registra. Si no se guardan los scores y decisiones versionados, no se puede demostrar el impacto.
