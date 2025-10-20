# Guía para Insertar Diagramas Mermaid en LTI-CER.md

Esta guía te indica exactamente dónde y qué tipo de diagrama Mermaid debes insertar en el documento `LTI-CER.md`.

---

## 📍 Ubicación de los Diagramas

### 1️⃣ CASO DE USO 1 - Smart Candidate Screening

**Ubicación:** Después de las "Postcondiciones" del Caso de Uso 1, línea ~278

**Buscar el texto:**
```
- Métricas de eficiencia del screening registradas

**[INSERTAR AQUÍ: DIAGRAMA MERMAID DEL CASO DE USO 1 - SMART CANDIDATE SCREENING]**
```

**Tipo de Diagrama:** Flowchart (graph TD)

**Contenido a incluir:**
```mermaid
graph TD
    A[Recruiter crea posición] --> B[IA genera/optimiza JD]
    B --> C[Publicación multi-canal automática]
    C --> D[Candidato aplica]
    D --> E[IA analiza CV]
    E --> F{Score de Compatibilidad}
    F -->|0-30| G[Auto-rechazo con email personalizado]
    F -->|31-69| H[Revisión manual requerida]
    F -->|70-100| I[Fast-track sugerido]
    G --> J[Candidato notificado]
    H --> K[Dashboard del Recruiter]
    I --> K
    K --> L{Decisión Recruiter}
    L -->|Aprobar| M[Avanza a siguiente fase]
    L -->|Rechazar| N[Feedback al modelo IA]
    L -->|Análisis profundo| O[IA genera reporte detallado]
    O --> L
    M --> P[Notificación a Hiring Manager]
    N --> Q[Modelo se re-entrena]
    
    style E fill:#ff9,stroke:#333,stroke-width:2px
    style F fill:#f96,stroke:#333,stroke-width:3px
    style K fill:#9cf,stroke:#333,stroke-width:2px
```

---

### 2️⃣ CASO DE USO 2 - Collaborative Interview Evaluation

**Ubicación:** Después de las "Postcondiciones" del Caso de Uso 2, línea ~365

**Buscar el texto:**
```
- Feedback loop para mejorar proceso de entrevistas

**[INSERTAR AQUÍ: DIAGRAMA MERMAID DEL CASO DE USO 2 - COLLABORATIVE INTERVIEW EVALUATION]**
```

**Tipo de Diagrama:** Sequence Diagram (sequenceDiagram)

**Contenido a incluir:**
```mermaid
sequenceDiagram
    participant C as Candidato
    participant S as Sistema LTI
    participant HM as Hiring Manager
    participant I1 as Entrevistador 1
    participant I2 as Entrevistador 2
    participant IA as Motor IA

    HM->>S: Crea panel de entrevistas
    S->>S: Auto-scheduling basado en disponibilidad
    S->>I1: Asigna entrevista + guía personalizada
    S->>I2: Asigna entrevista + guía personalizada
    
    I1->>C: Realiza video entrevista
    S->>IA: Transcribe y analiza en tiempo real
    IA->>S: Detecta momentos clave
    
    I1->>S: Completa scorecard
    S-->>I2: Notificación tiempo real
    S-->>HM: Notificación tiempo real
    
    I2->>S: Agrega comentarios
    I2->>C: Realiza su entrevista
    I2->>S: Completa scorecard
    
    S->>IA: Calcula consensus score
    IA->>S: Genera reporte consolidado
    
    alt Discrepancia alta
        S->>HM: Alerta: Discrepancia detectada
        HM->>S: Programa calibration call
    else Consensus claro
        S->>HM: Dashboard consolidado
    end
    
    HM->>S: Decisión final
    S->>C: Notificación resultado
    S->>S: Guarda historial para analytics
```

---

### 3️⃣ CASO DE USO 3 - Bias Detection & DEI Monitoring

**Ubicación:** Después de las "Postcondiciones" del Caso de Uso 3, línea ~450

**Buscar el texto:**
```
- Cultura organizacional más consciente

**[INSERTAR AQUÍ: DIAGRAMA MERMAID DEL CASO DE USO 3 - BIAS DETECTION & DEI MONITORING]**
```

**Tipo de Diagrama:** Flowchart (graph TD)

**Contenido a incluir:**
```mermaid
graph TD
    A[HR Manager configura objetivos DEI] --> B[Sistema inicia monitoreo continuo]
    
    B --> C1[Análisis Job Descriptions]
    B --> C2[Análisis Pipeline]
    B --> C3[Análisis Evaluaciones]
    
    C1 --> D1{Detecta sesgo<br/>de lenguaje?}
    D1 -->|Sí| E1[Alerta: Lenguaje no inclusivo]
    D1 -->|No| F1[OK]
    
    C2 --> D2{Tasas de avance<br/>dispares?}
    D2 -->|>15% diff| E2[Alerta: Disparidad en pipeline]
    D2 -->|Normal| F2[OK]
    
    C3 --> D3{Patrón de sesgo<br/>en evaluador?}
    D3 -->|Sí| E3[Alerta: Posible sesgo evaluador]
    D3 -->|No| F3[OK]
    
    E1 --> G[Categoriza severidad]
    E2 --> G
    E3 --> G
    
    G --> H{Nivel de<br/>severidad}
    H -->|Info| I1[Notificación dashboard]
    H -->|Warning| I2[Email + Dashboard]
    H -->|Critical| I3[Bloqueo + Alerta inmediata]
    
    I1 --> J[HR Manager revisa]
    I2 --> J
    I3 --> J
    
    J --> K{Tipo de<br/>acción}
    K -->|Corregir JD| L1[Re-writing asistido por IA]
    K -->|Revisar casos| L2[Drill-down en candidatos afectados]
    K -->|Training| L3[Programa sesión calibración]
    K -->|Cambio proceso| L4[Implementa blind screening]
    
    L1 --> M[Sistema aprende del feedback]
    L2 --> M
    L3 --> M
    L4 --> M
    
    M --> N[Genera reporte mensual DEI]
    N --> O[Dashboard ejecutivo]
    
    style E1 fill:#ff9999
    style E2 fill:#ff9999
    style E3 fill:#ff9999
    style I3 fill:#ff0000,color:#fff
```

---

### 4️⃣ MODELO ENTIDAD-RELACIÓN

**Ubicación:** Después del título "Modelo de Datos" y los principios, línea ~468

**Buscar el texto:**
```
5. **Compliance**: Campos para tracking de consentimientos y datos sensibles

**[INSERTAR AQUÍ: DIAGRAMA MERMAID DEL MODELO ENTIDAD-RELACIÓN]**
```

**Tipo de Diagrama:** Entity Relationship Diagram (erDiagram)

**Contenido a incluir:**
```mermaid
erDiagram
    COMPANY ||--o{ JOB_POSITION : has
    COMPANY ||--o{ USER : employs
    COMPANY ||--o{ DEPARTMENT : contains
    COMPANY {
        uuid id PK
        string name
        string industry
        int size_range
        jsonb dei_settings
        timestamp created_at
    }
    
    DEPARTMENT ||--o{ JOB_POSITION : owns
    DEPARTMENT {
        uuid id PK
        uuid company_id FK
        string name
        uuid head_user_id FK
    }
    
    USER ||--o{ JOB_POSITION : manages
    USER ||--o{ INTERVIEW : conducts
    USER ||--o{ EVALUATION : creates
    USER {
        uuid id PK
        uuid company_id FK
        string email
        string full_name
        enum role
        jsonb permissions
        timestamp last_login
    }
    
    JOB_POSITION ||--o{ APPLICATION : receives
    JOB_POSITION ||--o{ INTERVIEW_PANEL : has
    JOB_POSITION {
        uuid id PK
        uuid company_id FK
        uuid department_id FK
        uuid hiring_manager_id FK
        string title
        text description
        jsonb requirements
        jsonb ai_generated_jd
        enum status
        int openings_count
        timestamp created_at
        timestamp closed_at
    }
    
    CANDIDATE ||--o{ APPLICATION : submits
    CANDIDATE {
        uuid id PK
        string email
        string full_name
        string phone
        text resume_text
        string resume_url
        jsonb parsed_profile
        timestamp created_at
    }
    
    APPLICATION ||--o{ PIPELINE_STAGE : progresses_through
    APPLICATION ||--o{ EVALUATION : receives
    APPLICATION ||--o{ AI_ANALYSIS : analyzed_by
    APPLICATION {
        uuid id PK
        uuid job_position_id FK
        uuid candidate_id FK
        enum current_stage
        int ai_match_score
        jsonb ai_explanation
        timestamp applied_at
        timestamp last_updated
    }
    
    PIPELINE_STAGE ||--o{ INTERVIEW : schedules
    PIPELINE_STAGE {
        uuid id PK
        uuid application_id FK
        enum stage_type
        enum status
        timestamp entered_at
        timestamp exited_at
        uuid advanced_by_user_id FK
    }
    
    INTERVIEW_PANEL ||--o{ INTERVIEW : contains
    INTERVIEW_PANEL {
        uuid id PK
        uuid job_position_id FK
        string panel_name
        jsonb interviewer_ids
    }
    
    INTERVIEW ||--o{ EVALUATION : generates
    INTERVIEW ||--o{ VIDEO_RECORDING : records
    INTERVIEW {
        uuid id PK
        uuid application_id FK
        uuid panel_id FK
        uuid interviewer_id FK
        enum interview_type
        timestamp scheduled_at
        timestamp completed_at
        int duration_minutes
    }
    
    VIDEO_RECORDING ||--o{ TRANSCRIPT : has
    VIDEO_RECORDING {
        uuid id PK
        uuid interview_id FK
        string video_url
        jsonb ai_highlights
        timestamp uploaded_at
    }
    
    TRANSCRIPT {
        uuid id PK
        uuid video_recording_id FK
        text full_transcript
        jsonb timestamped_segments
        jsonb key_moments
    }
    
    EVALUATION ||--o{ SCORECARD_ITEM : contains
    EVALUATION {
        uuid id PK
        uuid application_id FK
        uuid interview_id FK
        uuid evaluator_id FK
        enum recommendation
        text overall_comments
        timestamp submitted_at
    }
    
    SCORECARD_ITEM {
        uuid id PK
        uuid evaluation_id FK
        string competency_name
        int score
        text comments
        int weight
    }
    
    AI_ANALYSIS {
        uuid id PK
        uuid application_id FK
        enum analysis_type
        jsonb analysis_results
        float confidence_score
        text explanation
        timestamp analyzed_at
        string model_version
    }
    
    BIAS_DETECTION {
        uuid id PK
        uuid company_id FK
        uuid job_position_id FK
        uuid application_id FK
        enum detection_type
        enum severity
        text description
        jsonb affected_demographics
        jsonb recommendations
        enum status
        timestamp detected_at
        uuid reviewed_by_user_id FK
    }
    
    COMPANY ||--o{ BIAS_DETECTION : monitors
    JOB_POSITION ||--o{ BIAS_DETECTION : flags
    APPLICATION ||--o{ BIAS_DETECTION : triggers
    
    ANALYTICS_EVENT {
        uuid id PK
        uuid company_id FK
        uuid user_id FK
        uuid job_position_id FK
        uuid application_id FK
        enum event_type
        jsonb event_data
        timestamp created_at
    }
    
    COMPANY ||--o{ ANALYTICS_EVENT : tracks
```

---

### 5️⃣ ARQUITECTURA DE ALTO NIVEL

**Ubicación:** Después del subtítulo "Diagrama de Arquitectura de Alto Nivel", línea ~890

**Buscar el texto:**
```
La siguiente arquitectura muestra todos los componentes del sistema LTI y sus interacciones:

**[INSERTAR AQUÍ: DIAGRAMA MERMAID DE ARQUITECTURA COMPLETA]**
```

**Tipo de Diagrama:** Graph (graph TB)

**Contenido a incluir:**
```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web App React/Next.js]
        MOBILE[Mobile App React Native]
    end
    
    subgraph "CDN & Edge"
        CDN[CloudFront/Cloudflare]
    end
    
    subgraph "API Layer"
        APIGW[API Gateway Kong]
        WS[WebSocket Server]
    end
    
    subgraph "Backend Services"
        AUTH[User & Auth Service]
        JOB[Job Management Service]
        CAND[Candidate Service]
        APP[Application Service]
        AI[AI Engine Service ⭐]
        INT[Interview Service]
        EVAL[Evaluation Service]
        ANALYTICS[Analytics Service]
        NOTIF[Notification Service]
        INTEGR[Integration Service]
    end
    
    subgraph "AI/ML Infrastructure"
        MODEL[Model Serving TF/SageMaker]
        TRAIN[Training Pipeline MLflow]
        FEATURE[Feature Store]
    end
    
    subgraph "Data Layer"
        PG[(PostgreSQL)]
        MONGO[(MongoDB)]
        REDIS[(Redis Cache)]
        S3[(S3/GCS Storage)]
        ES[(Elasticsearch)]
    end
    
    subgraph "Message Queue"
        QUEUE[RabbitMQ/SQS]
        KAFKA[Apache Kafka]
    end
    
    subgraph "External Services"
        OPENAI[OpenAI API]
        LINKEDIN[LinkedIn API]
        CALENDAR[Google Calendar]
        VIDEO[Video Service Twilio]
    end
    
    subgraph "Monitoring"
        MONITOR[DataDog/New Relic]
        LOGS[ELK Stack]
        METRICS[Prometheus/Grafana]
    end
    
    WEB --> CDN
    MOBILE --> CDN
    CDN --> APIGW
    CDN --> WS
    
    APIGW --> AUTH
    APIGW --> JOB
    APIGW --> CAND
    APIGW --> APP
    APIGW --> AI
    APIGW --> INT
    APIGW --> EVAL
    APIGW --> ANALYTICS
    APIGW --> INTEGR
    
    WS --> NOTIF
    
    AUTH --> PG
    AUTH --> REDIS
    
    JOB --> PG
    JOB --> ES
    JOB --> QUEUE
    
    CAND --> PG
    CAND --> MONGO
    CAND --> S3
    CAND --> ES
    
    APP --> PG
    APP --> QUEUE
    APP --> KAFKA
    
    AI --> MODEL
    AI --> MONGO
    AI --> FEATURE
    AI --> OPENAI
    
    INT --> PG
    INT --> S3
    INT --> VIDEO
    INT --> QUEUE
    
    EVAL --> PG
    EVAL --> QUEUE
    
    ANALYTICS --> MONGO
    ANALYTICS --> KAFKA
    ANALYTICS --> ES
    
    NOTIF --> REDIS
    NOTIF --> QUEUE
    
    INTEGR --> LINKEDIN
    INTEGR --> CALENDAR
    
    MODEL --> FEATURE
    TRAIN --> MODEL
    TRAIN --> FEATURE
    
    QUEUE --> NOTIF
    QUEUE --> AI
    QUEUE --> ANALYTICS
    
    KAFKA --> ANALYTICS
    KAFKA --> LOGS
    
    AUTH -.-> MONITOR
    JOB -.-> MONITOR
    AI -.-> MONITOR
    ANALYTICS -.-> METRICS
    
    style AI fill:#ff9,stroke:#333,stroke-width:4px
    style MODEL fill:#9f9,stroke:#333,stroke-width:2px
    style APIGW fill:#99f,stroke:#333,stroke-width:2px
```

---

### 6️⃣ FLUJO DE DATOS - Sequence Diagram

**Ubicación:** Después de la descripción del flujo "Paso 11: Analytics", línea ~930

**Buscar el texto:**
```
11. Analytics Service consume evento y actualiza métricas en tiempo real

**[INSERTAR AQUÍ: DIAGRAMA MERMAID SEQUENCE DEL FLUJO DE DATOS]**
```

**Tipo de Diagrama:** Sequence Diagram (sequenceDiagram)

**Contenido a incluir:**
```mermaid
sequenceDiagram
    participant C as Candidato
    participant WEB as Web App
    participant API as API Gateway
    participant APP as Application Service
    participant CAND as Candidate Service
    participant S3 as S3 Storage
    participant Q as Message Queue
    participant AI as AI Engine
    participant MODEL as ML Models
    participant NOTIF as Notification Service
    participant REC as Recruiter
    
    C->>WEB: Envía aplicación + CV
    WEB->>API: POST /applications
    API->>APP: Create Application
    APP->>CAND: Get/Create Candidate
    
    alt Nuevo candidato
        CAND->>S3: Upload CV file
        S3-->>CAND: URL
        CAND->>CAND: Save candidate
    end
    
    APP->>APP: Create application record
    APP->>Q: Publish: new_application_event
    APP-->>API: 201 Created
    API-->>WEB: Application ID
    WEB-->>C: Confirmación
    
    Q->>AI: Consume: new_application_event
    AI->>S3: Fetch CV
    S3-->>AI: CV file
    
    AI->>MODEL: Parse CV (NLP)
    MODEL-->>AI: Structured data
    
    AI->>MODEL: Calculate match score
    MODEL-->>AI: Score + explanation
    
    AI->>MODEL: Predict success likelihood
    MODEL-->>AI: Prediction
    
    AI->>MODEL: Detect potential bias
    MODEL-->>AI: Bias flags
    
    AI->>APP: Update application (score, analysis)
    APP->>CAND: Update candidate (parsed profile)
    
    AI->>Q: Publish: application_analyzed
    
    Q->>NOTIF: Consume: application_analyzed
    
    alt High score (>70)
        NOTIF->>REC: Email: "Hot candidate!"
    else Medium score (30-70)
        NOTIF->>REC: Dashboard notification
    else Low score (<30)
        NOTIF->>C: Auto-rejection email
    end
```

---

## 📝 Instrucciones de Uso

1. **Abre el archivo** `LTI-CER.md` en tu editor
2. **Busca cada marcador** usando Ctrl+F (o Cmd+F en Mac)
3. **Reemplaza el texto del marcador** con el código Mermaid correspondiente
4. **Elimina las imágenes placeholder** (image.png, image-1.png, image-2.png, diagram-2025-10-20-031454.png)
5. **Guarda el archivo**
6. **Previsualiza** en GitHub o en un editor compatible con Mermaid para verificar

---

## ✅ Checklist de Diagramas

- [ ] Diagrama 1: Caso de Uso 1 - Smart Candidate Screening (Flowchart)
- [ ] Diagrama 2: Caso de Uso 2 - Collaborative Interview (Sequence)
- [ ] Diagrama 3: Caso de Uso 3 - Bias Detection (Flowchart)
- [ ] Diagrama 4: Modelo Entidad-Relación (erDiagram)
- [ ] Diagrama 5: Arquitectura de Alto Nivel (Graph)
- [ ] Diagrama 6: Flujo de Datos (Sequence)

---

## 🎨 Notas sobre Mermaid

- Todos los diagramas están listos para copiar y pegar
- Los estilos (`style`) están incluidos para destacar elementos importantes
- Los diagramas son responsivos y se adaptan al tamaño de pantalla
- GitHub renderiza Mermaid nativamente desde 2022

---

**¡Listo!** Con estos 6 diagramas tu documentación estará completa y visualmente profesional.
