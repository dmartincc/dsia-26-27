# Diagramas — Sistema autónomo de monitorización y optimización hospitalaria (HospitalCare)

Notebook: [solucion_monitorizacion_hospitalaria.ipynb](solucion_monitorizacion_hospitalaria.ipynb)

<a id="hospital-p3"></a>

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

**En este caso:** jerarquía física `HOSPITAL → UNIDAD → CAMA`; `EPISODIO` y `MOVIMIENTO` (ingresos, traslados, altas) son los eventos; `OCUPACION_HORARIA` es el *snapshot* agregado que alimenta los dashboards. El paciente aparece solo como `PACIENTE_PSEUDO` (token, grupo de edad, CP a 3 dígitos): la privacidad se ve en el propio modelo.

**Diagrama:**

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

**Código Mermaid (sin renderizar):** cópialo en [mermaid.live](https://mermaid.live) o en un bloque ` ```mermaid ` de cualquier `.md` para editarlo.

```text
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

<a id="hospital-p6"></a>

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

**En este caso:** los eventos del HIS, urgencias y camas (HL7/FHIR) van por **streaming**; RR. HH., laboratorio, histórico y calendario por **batch**. Justo después de Bronze hay un paso de **pseudonimización** antes de cualquier uso. Silver es el **modelo canónico común** de los cuatro centros. El motor de alertas combina previsiones (batch) con la ocupación en tiempo real; los consumidores son responsables de planificación, no decisiones clínicas.

**Diagrama:**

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

**Código Mermaid (sin renderizar):** cópialo en [mermaid.live](https://mermaid.live) o en un bloque ` ```mermaid ` de cualquier `.md` para editarlo.

```text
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
