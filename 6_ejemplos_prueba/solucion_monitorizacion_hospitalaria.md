# Solución — Sistema autónomo de monitorización y optimización hospitalaria (HospitalCare)

> Solución modelo. Cada apartado termina con **"Para la nota máxima"**: lo que distingue una respuesta excelente de una correcta. Se acepta cualquier diseño coherente y justificado.
>
> **Nota para el profesor:** la pregunta 7 del enunciado dice "reduce las roturas de stock" (texto copiado del caso de inventario). Aquí se responde en términos del caso: **reduce la saturación y los tiempos de espera y mejora la eficiencia en el uso de camas y personal**. Conviene corregir el enunciado.

---

## 1. Análisis de negocio (1 punto)

**a) Problema empresarial.** La red de cuatro hospitales **no anticipa la demanda asistencial** y planifica con información incompleta y dispersa en muchos sistemas. Resultado: retrasos en urgencias, ocupación de camas muy variable (picos de saturación junto a camas infrautilizadas) y una asignación de personal y recursos que no se ajusta a la demanda. El problema es de **planificación operativa de capacidad**: ajustar camas, personal y recursos a una demanda que hoy no se prevé. No es un problema clínico: el sistema **no decide sobre pacientes**.

**b) Tres KPIs:**

| KPI | Fórmula | Objetivo |
|---|---|---|
| **Tiempo de espera en urgencias** | p50/p90 del tiempo llegada → primera atención (y % atendidos dentro del tiempo objetivo de su nivel de triaje) | ↓ |
| **Ocupación de camas y horas de saturación** | camas ocupadas / camas disponibles por unidad y hora; nº de horas con ocupación > 90 % | Ocupación estable (85–90 %), ↓ horas de saturación |
| **Precisión de la previsión de demanda** | WAPE/MAPE de llegadas a urgencias e ingresos previstos vs reales (horizonte 24–72 h) | ↓ (p. ej. < 15 %) |

Complementarios: tiempo de espera para cama tras la decisión de ingreso (*boarding time*), estancia media, % de altas antes de las 12:00, ratio pacientes/enfermería frente al objetivo, horas extra y personal de refuerzo, derivaciones entre centros.

**c) Cómo mejora la información la planificación:**

- **De reactivo a anticipado**: prever llegadas e ingresos 24–72 h permite **ajustar turnos** (refuerzos, guardias) y **preparar camas** (adelantar altas, abrir unidades de expansión) antes del pico.
- **Visión integrada de la red**: con la ocupación de los cuatro centros en un solo sitio se pueden **redistribuir pacientes y recursos** entre hospitales.
- **Detección temprana de saturación**: alertas cuando urgencias o las camas se acercan al umbral, con tiempo para actuar.
- **Detección de cuellos de botella**: tiempos de laboratorio y de alta que bloquean camas.
- **Planificación estacional**: gripe, verano, festivos (calendario) para la planificación anual de plantilla.
- **Decisiones basadas en datos** en lugar de en la experiencia y en información incompleta.

> **Para la nota máxima:** formular el problema como un desajuste capacidad-demanda, KPIs con fórmula y objetivo, y dejar claro que el sistema **apoya la planificación**, sin hacer de soporte clínico.

---

## 2. Procesamiento de datos (1 punto)

**a) Información que requiere tiempo real (streaming / micro-batch de minutos):**

- **Urgencias**: llegadas, nivel de triaje, estado (en espera, en box, en observación) y tiempos de espera, para detectar saturación en curso.
- **Gestión de camas**: ocupación, camas libres, en limpieza o bloqueadas.
- **Eventos del HIS**: ingresos, altas y traslados, que cambian la ocupación al momento.
- **Decisiones de ingreso pendientes de cama** (*boarding*).

**b) Información que puede procesarse diariamente (batch):**

- **Recursos humanos**: turnos planificados y disponibilidad (cambian con poca frecuencia; con una actualización a cada cambio de turno basta).
- **Laboratorio**: tiempos medios de procesamiento y actividad (análisis de cuellos de botella).
- **Histórico hospitalario y calendario**: patrones de demanda, festivos y estacionalidad.
- **Episodios completos** (estancia, diagnóstico agregado para analítica), KPIs diarios, reentrenamiento de modelos y previsiones a 24–72 h (que se recalculan cada pocas horas).

**c) Integración de hospitales con formatos distintos:**

1. **Ingesta por adaptadores** por centro y sistema: mensajes **HL7 v2** del HIS, API **FHIR** si existe, ficheros CSV/BD de los sistemas de camas y RR. HH., CDC sobre las bases de datos.
2. **Bronze**: se guarda el formato original de cada hospital, con `hospital_id`, sistema origen y hora de ingesta.
3. **Modelo canónico común** en Silver, basado en un estándar (**FHIR**: `Encounter`, `Location`, `Patient` pseudonimizado):
   - **Tablas de mapeo** (*mapping*) por hospital: códigos de unidad, de tipo de cama, de triaje (p. ej. Manchester ↔ SET, unificados a 5 niveles) y estados.
   - Normalización de fechas (zona horaria), unidades y tipos.
   - **Diccionario de datos y contratos de datos** por fuente: el esquema esperado se valida y los cambios de esquema se detectan.
4. **Maestros comunes** (MDM): catálogo único de hospitales, unidades y camas.
5. Los registros que no mapean van a **cuarentena** con su motivo, para corregir la tabla de mapeo y reprocesar.

> **Para la nota máxima:** separar tiempo real y diario según la decisión que alimentan, estándares sanitarios (HL7/FHIR), modelo canónico con tablas de mapeo y contratos de datos con detección de cambios de esquema.

---

## 3. Modelo de datos y almacenamiento (1 punto)

```mermaid
erDiagram
    HOSPITAL ||--o{ UNIDAD : tiene
    UNIDAD ||--o{ CAMA : tiene
    HOSPITAL ||--o{ EPISODIO : ""
    PACIENTE_PSEUDO ||--o{ EPISODIO : ""
    EPISODIO ||--o{ MOVIMIENTO : "ingreso / traslado / alta"
    CAMA ||--o{ MOVIMIENTO : ""
    EPISODIO ||--o| URGENCIA : "puede iniciarse en"
    UNIDAD ||--o{ OCUPACION_HORARIA : ""
    UNIDAD ||--o{ RECURSO_TURNO : ""
    UNIDAD ||--o{ PREVISION : ""
    PREVISION ||--o{ ALERTA : origina

    HOSPITAL {
        int hospital_id
        string nombre
        string area
        int camas_totales
    }
    UNIDAD {
        int unidad_id
        int hospital_id
        string tipo
        int capacidad
    }
    CAMA {
        int cama_id
        int unidad_id
        string tipo
        string estado
    }
    PACIENTE_PSEUDO {
        string paciente_token
        int grupo_edad
        string sexo
        string codigo_postal_3
    }
    EPISODIO {
        string episodio_id
        string paciente_token
        int hospital_id
        string tipo
        timestamp ingreso
        timestamp alta
        string servicio
        string grupo_diagnostico
    }
    MOVIMIENTO {
        string movimiento_id
        string episodio_id
        int cama_id
        string tipo
        timestamp event_time
    }
    URGENCIA {
        string episodio_id
        timestamp llegada
        int nivel_triaje
        timestamp primera_atencion
        timestamp salida
        string destino
    }
    OCUPACION_HORARIA {
        int unidad_id
        timestamp hora
        int camas_ocupadas
        int camas_disponibles
        int pacientes_espera
    }
    RECURSO_TURNO {
        int unidad_id
        date fecha
        string turno
        string categoria
        int plantilla_planificada
        int plantilla_real
    }
    PREVISION {
        int unidad_id
        timestamp generada
        timestamp objetivo
        string variable
        float p50
        float p90
        string version_modelo
    }
    ALERTA {
        string alerta_id
        int unidad_id
        string tipo
        int severidad
        string estado
        string accion_tomada
        timestamp creada
    }
```

- **Hechos**: `MOVIMIENTO` (eventos), `URGENCIA`, `OCUPACION_HORARIA` (*snapshot* agregado por hora, la tabla clave para los dashboards), `RECURSO_TURNO`, `PREVISION` y `ALERTA` (versionadas, para evaluar).
- **Dimensiones**: hospital, unidad, cama y fecha/hora (SCD2 en unidades y camas porque la capacidad cambia).
- Capas: **Bronze** (mensajes HL7/FHIR y ficheros originales, acceso muy restringido), **Silver** (modelo canónico pseudonimizado), **Gold** (estrella de ocupación, demanda y recursos, sin datos identificativos).

**Privacidad** (RGPD art. 9: datos de salud de categoría especial; LOPDGDD; Esquema Nacional de Seguridad):

- **Minimización**: para planificar solo hacen falta recuentos, tiempos y grupos, no nombres, DNI ni historia clínica. Se ingiere solo lo necesario.
- **Pseudonimización** en el primer paso tras Bronze: `paciente_token = HMAC(NHC, clave en KMS)`; la clave la custodia el hospital. Las fechas de nacimiento se reducen a grupo de edad, el código postal a 3 dígitos y los diagnósticos a grupos agregados.
- **Gold y dashboards con datos agregados** (por unidad y hora), con umbral mínimo de recuento (*k-anonimato*: no se muestran celdas con menos de 5 pacientes).
- **Control de acceso por rol** (los planificadores ven agregados; solo personal autorizado accede a Silver), cifrado en reposo y en tránsito, logs de acceso auditables, retención limitada de Bronze, evaluación de impacto (EIPD) y DPO.
- **Sin decisiones clínicas**: el sistema genera alertas de **capacidad y planificación**, nunca recomendaciones sobre un paciente concreto.

> **Para la nota máxima:** modelo que permite calcular la ocupación por unidad y hora, previsiones y alertas versionadas, y una privacidad concreta (pseudonimización con HMAC, agregación, k-anonimato, RBAC, base legal RGPD art. 9), no solo "anonimizar los datos".

---

## 4. Modelo o modelos de predicción (1 punto)

**Modelo 1 — Previsión de demanda de urgencias**

- **Target**: nº de llegadas a urgencias por hospital y hora (o bloque de 4 h) para las próximas 24–72 h, también por nivel de triaje. Se predicen p50 y p90 (para planificar el escenario pesimista).
- **Features**: lags (misma hora del día anterior y de la semana anterior), medias móviles, hora, día de la semana, mes, festivos y puentes (calendario), estacionalidad (gripe), tendencia, eventos locales, meteorología (frío o calor extremo), opcionalmente datos de vigilancia epidemiológica.
- **Modelo**: *gradient boosting* con pérdida cuantílica (o Prophet/SARIMA como alternativa y **baseline estacional *naive***). Es adecuado porque la demanda tiene una estacionalidad múltiple (hora, día, año) muy marcada, efectos de festivos y no linealidades. Validación con *backtesting* temporal.

**Modelo 2 — Previsión de ocupación de camas y altas**

- **Target**: camas ocupadas por unidad a 24/48/72 h (equivalente a ingresos previstos − altas previstas).
- **Features**: ocupación actual, ingresos previstos (urgencias × tasa de ingreso + programados), estancia transcurrida de los pacientes ingresados y distribución de la estancia por servicio y grupo, altas programadas, día de la semana (pocas altas en fin de semana).
- **Modelo**: *gradient boosting* o un modelo de estancia (análisis de supervivencia sobre la duración del episodio) agregado por unidad. Es útil porque las altas son el principal factor que libera camas.

**Modelo 3 (opcional) — Necesidad de personal**: a partir de la demanda prevista y los ratios objetivo (pacientes por enfermera), una regla o un optimizador calcula el personal necesario por turno y lo compara con el planificado.

**Integración en el pipeline**: las previsiones se ejecutan en **batch cada 4–6 h** (y a diario para 72 h) tras actualizar Gold. Leen las features de Gold, escriben `PREVISION` con `version_modelo`, fecha de generación y fecha objetivo. El **motor de alertas** combina las previsiones con la ocupación en tiempo real (streaming) y reglas de umbral. El reentrenamiento es mensual (o tras cambios de capacidad), con registro de modelos y comparación con la baseline.

**Acción de negocio** (apoyo a la planificación, sin decisiones clínicas):

| Predicción | Acción recomendada (la decide el responsable) |
|---|---|
| Llegadas p90 a urgencias > capacidad en las próximas 12 h | Alerta al jefe de guardia: activar el plan de refuerzo, llamar a personal de reserva |
| Ocupación prevista > 95 % en 48 h en una unidad | Recomendar adelantar altas planificadas, abrir camas de expansión o coordinar traslados con otro centro con capacidad |
| Plantilla planificada < necesaria por la demanda prevista | Alerta a RR. HH. y a supervisión para cubrir turnos |
| Tiempo de laboratorio anómalo | Alerta operativa al laboratorio (cuello de botella que retrasa altas) |

Cada alerta guarda la acción tomada para medir su efecto y mejorar el sistema.

> **Para la nota máxima:** targets operativos (llegadas, ocupación) con horizonte y granularidad, cuantiles para el peor caso, baseline estacional, validación temporal, y acciones de capacidad decididas por responsables humanos, nunca clínicas.

---

## 5. Automatización y fiabilidad (1 punto)

- **Actualización automática de indicadores**: el streaming (Kafka + Flink/Spark) actualiza la ocupación y la situación de urgencias en tiempo casi real; un orquestador (Airflow) ejecuta los DAG periódicos (`ingesta batch → calidad → silver → gold → previsiones → alertas → refresco de dashboards`) cada 4–6 h y a diario, con dependencias explícitas.
- **Detección de datos incompletos**:
  - Controles de **frescura**: alerta si un hospital no envía eventos en X minutos (lo normal es un flujo continuo).
  - Controles de **volumen**: un hospital envía muchos menos ingresos de lo habitual.
  - **Completitud** y consistencia: campos obligatorios, altas sin ingreso, cama ocupada por dos episodios, ocupación > capacidad.
  - Conciliación entre sistemas (las camas ocupadas según el sistema de camas deben coincidir con los episodios activos del HIS).
  - Si faltan datos, el dashboard muestra **"dato incompleto"** para ese centro y la previsión se marca como degradada, en lugar de mostrar cifras incorrectas.
- **Recuperación ante errores**: reintentos con *backoff*; tareas **idempotentes** por partición (hospital, fecha y hora) con `MERGE`; Bronze inmutable para hacer *backfill*; *checkpoints* en el streaming; *dead-letter* para mensajes HL7 mal formados; si un modelo falla, se publica la previsión anterior o la baseline estacional con aviso (degradación controlada).
- **Monitorización de procesos**: duración y fallos de los DAG, *lag* del streaming, latencia de actualización del dashboard (SLA: ocupación actualizada en < 5 min), alertas al equipo de datos (guardia técnica 24/7, porque el hospital no para); monitorización del modelo (error de la previsión del día anterior, *drift*).
- **Trazabilidad de resultados**: linaje de extremo a extremo (cada indicador y previsión registra los datos de origen, la versión de la transformación y del modelo, y la hora); las alertas guardan la previsión que las disparó y la acción tomada; logs de acceso a datos de salud auditables.

> **Para la nota máxima:** controles específicos de completitud por centro (frescura y volumen), mostrar "dato incompleto" en vez de un dato falso, idempotencia y *backfill*, y monitorización 24/7.

---

## 6. Arquitectura y pipeline (3 puntos)

```mermaid
flowchart LR
    subgraph H[Sistemas hospitalarios x4 centros]
        HIS[HIS<br/>ingresos/altas/episodios]
        URG[Urgencias<br/>llegadas, triaje, esperas]
        CAMAS[Gestión de camas]
        RRHH[Recursos humanos<br/>turnos]
        LAB[Laboratorio]
        HISTO[Histórico]
        CAL[Calendario/festivos]
    end

    HIS -- HL7/FHIR eventos --> EVT[Ingesta de eventos<br/>Kafka]
    URG -- eventos --> EVT
    CAMAS -- eventos --> EVT
    RRHH --> BATCH[Ingesta batch<br/>CDC / ficheros]
    LAB --> BATCH
    HISTO --> BATCH
    CAL --> BATCH

    EVT --> BRONZE[(Bronze / Raw<br/>formato original por centro,<br/>acceso restringido)]
    BATCH --> BRONZE
    BRONZE --> PSEUDO[Pseudonimización<br/>+ minimización]
    PSEUDO --> DQ{Control de calidad<br/>esquema, completitud,<br/>frescura, consistencia}
    DQ -. KO .-> QUAR[(Cuarentena)]
    QUAR -. mapeo corregido .-> REPRO[Reprocesamiento]
    REPRO -.-> DQ
    DQ -- OK --> SILVER[(Silver<br/>modelo canónico común<br/>FHIR-like)]
    SILVER --> GOLD[(Gold<br/>modelo analítico de ocupación:<br/>ocupación horaria, urgencias,<br/>recursos, KPIs)]
    EVT --> RT[Procesador streaming<br/>ocupación y espera en tiempo real]
    RT --> GOLD
    GOLD --> PRED[Motor de predicción<br/>demanda urgencias, ocupación,<br/>necesidad de personal]
    PRED --> GOLD
    GOLD --> RULES[Motor de alertas<br/>reglas de umbral + previsiones]
    RT --> RULES
    RULES --> ALERTS[(Alertas de planificación)]
    ALERTS --> NOTIF[Notificaciones<br/>jefe de guardia, supervisión,<br/>RR. HH., gestión de camas]
    GOLD --> DASH[Dashboards operativos<br/>por centro y red]
    ALERTS --> DASH
    NOTIF --> FEED[Acción tomada / feedback]
    FEED --> GOLD

    ORQ[Orquestador Airflow] -.-> BATCH
    ORQ -.-> DQ
    ORQ -.-> SILVER
    ORQ -.-> GOLD
    ORQ -.-> PRED
    MON[Monitorización 24/7<br/>frescura, lag, errores,<br/>SLA, drift, accesos] -.-> EVT
    MON -.-> DQ
    MON -.-> RT
    MON -.-> PRED
```

**Explicación de los componentes:**

| Componente | Función | Tipo |
|---|---|---|
| **Sistemas hospitalarios** | HIS, urgencias, camas, RR. HH., laboratorio, histórico y calendario de los cuatro centros | Origen |
| **Ingesta de eventos (Kafka)** | Recibe en continuo los eventos HL7/FHIR de ingresos, altas, traslados, llegadas y cambios de cama | Streaming |
| **Ingesta batch** | Cargas incrementales de turnos, laboratorio, histórico y calendario | Batch |
| **Bronze / Raw** | Copia fiel por centro (auditoría y reprocesado), cifrada y con acceso muy restringido | Almacena |
| **Pseudonimización** | Tokeniza identificadores (HMAC), reduce la granularidad y elimina campos no necesarios | Transforma (privacidad) |
| **Control de calidad** | Esquema, completitud, frescura por centro, consistencia entre sistemas; envía los fallos a cuarentena | Transforma / controla |
| **Cuarentena + reprocesamiento** | Registros no mapeados o inconsistentes; tras corregir el mapeo se reprocesan | Almacena |
| **Silver** | Modelo canónico común (mapeo de unidades, triaje y estados de los cuatro hospitales) | Transforma + almacena |
| **Procesador streaming** | Calcula la ocupación y las esperas actuales minuto a minuto | Streaming, transforma |
| **Gold — modelo analítico de ocupación** | Estrella de ocupación horaria, urgencias, recursos, KPIs y previsiones | Almacena |
| **Motor de predicción** | Previsión de llegadas, ocupación y personal necesario; versionado | Lógica de negocio (batch) |
| **Motor de alertas** | Combina umbrales en tiempo real con previsiones y genera alertas de capacidad priorizadas | Lógica de negocio |
| **Alertas / notificaciones** | Avisos a los responsables con la acción recomendada | Serving / consumo |
| **Dashboards** | Vista operativa por centro y de toda la red: ocupación, esperas, previsión, alertas | Consumo |
| **Feedback** | Registra la acción tomada para medir su efecto | Datos de negocio |
| **Orquestador** | Planifica la parte batch, dependencias, reintentos y *backfill* | Control |
| **Monitorización** | Frescura y completitud por centro, *lag*, SLA, *drift* y auditoría de accesos | Control |

**Flujos:**

- **Datos**: sistemas → ingesta (eventos y batch) → Bronze → pseudonimización → calidad → Silver → Gold → predicción y alertas → dashboards y notificaciones.
- **Control**: orquestador (batch) y streaming continuo con *checkpoints*; *gates* de calidad; cuarentena; reintentos; monitorización 24/7.
- **Negocio**: evento asistencial → ocupación y espera → previsión → alerta de saturación → decisión del responsable (refuerzo, altas, traslado) → KPI mejorado.

**ETL vs ELT**: **ELT** para el camino analítico (se conserva el original, se transforma en el lakehouse y se reprocesa al corregir mapeos), pero con una **transformación previa de privacidad** (pseudonimización) antes de que los datos sean accesibles fuera de Bronze.

> **Para la nota máxima:** todos los elementos obligatorios presentes y explicados, privacidad integrada en el pipeline (no como un añadido), integración multi-centro con modelo canónico, separación de tiempo real y batch, y feedback de las acciones.

---

## 7. Impacto empresarial (2 puntos)

*(El enunciado dice "roturas de stock": se interpreta como **reducción de la saturación y de las esperas y mejora de la eficiencia en el uso de camas y personal**.)*

**Cómo demostrarlo:**

1. **Línea base** (al menos 12 meses previos, para cubrir la estacionalidad, desde Bronze/Gold): tiempos de espera en urgencias por nivel de triaje, horas de saturación, ocupación media y su variabilidad, *boarding time*, horas extra y refuerzos de última hora, error de la planificación manual.
2. **Despliegue escalonado** (*stepped-wedge*): activar el sistema hospital a hospital (p. ej. un centro cada 2 meses). En cada periodo hay centros con y sin sistema, lo que permite comparar la evolución con controles (**diferencias en diferencias**) y separar el efecto del sistema de la estacionalidad (gripe, verano). Comparar también con el mismo periodo del año anterior.
3. **Métricas de impacto**:
   - Tiempo de espera p50/p90 en urgencias ↓ y % atendidos en el tiempo objetivo ↑.
   - Horas de saturación ↓ y ocupación más estable (desviación ↓).
   - *Boarding time* ↓ y % de altas antes de las 12:00 ↑.
   - Eficiencia: horas extra y contrataciones de última hora ↓ (en €), derivaciones innecesarias ↓, estancias evitables ↓ (camas-día liberadas × coste por cama-día).
   - Uso del sistema: % de alertas con acción tomada y tiempo de reacción.
4. **Atribución por alerta**: comparar episodios de previsión de saturación en los que se actuó con aquellos en los que no (con cautela por el sesgo de selección) y la precisión de las previsiones a 24–72 h frente a la baseline.
5. **Valor económico**: camas-día liberadas × coste, ahorro en horas extra y personal eventual, menos derivaciones externas, frente al coste del sistema → ROI. También impacto en calidad asistencial y satisfacción, aunque no es monetario.

**Relación indicadores ↔ arquitectura:**

| Indicador de impacto | Componente que lo hace posible |
|---|---|
| Tiempo de espera en urgencias | `URGENCIA` (llegada → primera atención) en Gold, alimentada por el streaming de urgencias |
| Horas de saturación, ocupación | `OCUPACION_HORARIA` (procesador streaming + Gold) |
| Precisión de la previsión | `PREVISION` versionada vs real en Gold |
| Ajuste de personal y horas extra | `RECURSO_TURNO` (planificado vs real) + previsión de necesidad |
| Efecto de las alertas | `ALERTA.accion_tomada` (feedback) unido a la ocupación y las esperas posteriores |
| Comparación por centro (stepped-wedge) | `HOSPITAL` + fecha de activación; Bronze permite reconstruir la línea base |
| Fiabilidad de los datos | Controles de calidad y monitorización (si un centro tiene datos incompletos, su KPI no es válido ese día) |

> **Para la nota máxima:** diseño de evaluación causal adaptado al ámbito hospitalario (despliegue escalonado por centro, control de la estacionalidad), métricas operativas y económicas, y cada KPI ligado a la tabla o el componente que lo genera. Los datos incompletos invalidan la comparación, de ahí la importancia de los controles de calidad.
