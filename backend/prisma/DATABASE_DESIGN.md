# 📚 Diccionario de Datos - LTI Talent Tracking System

## 📋 Índice
1. [Descripción General](#descripción-general)
2. [Diagrama de Relación de Entidades](#diagrama-de-relación-de-entidades)
3. [Enumeraciones (ENUMs)](#enumeraciones-enums)
4. [Diccionario de Tablas](#diccionario-de-tablas)
5. [Relaciones entre Tablas](#relaciones-entre-tablas)
6. [Índices y Optimizaciones](#índices-y-optimizaciones)
7. [Reglas de Integridad](#reglas-de-integridad)
8. [Consideraciones de Diseño](#consideraciones-de-diseño)

---

## 📖 Descripción General

Este modelo de datos soporta un **Sistema de Seguimiento de Talento (ATS)** completo que permite a empresas gestionar posiciones, candidatos, aplicaciones y procesos de entrevista de manera estructurada y eficiente.

### Características Principales:
- ✅ Gestión de múltiples empresas y sus empleados
- ✅ Configuración flexible de flujos de entrevista
- ✅ Tracking completo de aplicaciones y candidatos
- ✅ Sistema de entrevistas con puntuación y resultados
- ✅ Auditoría con timestamps automáticos
- ✅ Normalización mediante ENUMs
- ✅ Optimización con índices estratégicos

### Tecnologías:
- **ORM:** Prisma 5.x
- **Base de Datos:** PostgreSQL
- **Lenguaje:** TypeScript

---

## 🔄 Diagrama de Relación de Entidades

```mermaid
erDiagram
    COMPANY ||--o{ EMPLOYEE : employs
    COMPANY ||--o{ POSITION : offers
    EMPLOYEE ||--o{ INTERVIEW : conducts
    
    INTERVIEW_TYPE ||--o{ INTERVIEW_STEP : defines
    INTERVIEW_FLOW ||--o{ INTERVIEW_STEP : contains
    INTERVIEW_FLOW ||--o{ POSITION : assigns
    
    POSITION ||--o{ APPLICATION : receives
    
    CANDIDATE ||--o{ EDUCATION : has
    CANDIDATE ||--o{ WORK_EXPERIENCE : has
    CANDIDATE ||--o{ RESUME : uploads
    CANDIDATE ||--o{ APPLICATION : submits
    
    APPLICATION ||--o{ INTERVIEW : schedules
    INTERVIEW_STEP ||--o{ INTERVIEW : uses

    COMPANY {
        int id PK
        string name
        string website
        string industry
        string size
        string logo
        datetime createdAt
        datetime updatedAt
    }
    
    EMPLOYEE {
        int id PK
        int companyId FK
        string name
        string email UK
        enum role
        boolean isActive
        datetime createdAt
        datetime updatedAt
    }
    
    POSITION {
        int id PK
        int companyId FK
        int interviewFlowId FK
        string title
        text description
        enum status
        boolean isVisible
        string location
        text jobDescription
        text requirements
        text responsibilities
        decimal salaryMin
        decimal salaryMax
        enum employmentType
        text benefits
        text companyDescription
        datetime applicationDeadline
        string contactInfo
        int viewCount
        int applicationCount
        boolean isRemote
        int experienceYears
        datetime createdAt
        datetime updatedAt
    }
    
    INTERVIEW_FLOW {
        int id PK
        string description
        datetime createdAt
        datetime updatedAt
    }
    
    INTERVIEW_STEP {
        int id PK
        int interviewFlowId FK
        int interviewTypeId FK
        string name
        int orderIndex
    }
    
    INTERVIEW_TYPE {
        int id PK
        string name UK
        text description
    }
    
    CANDIDATE {
        int id PK
        string firstName
        string lastName
        string email UK
        string phone
        string address
        datetime createdAt
        datetime updatedAt
    }
    
    APPLICATION {
        int id PK
        int positionId FK
        int candidateId FK
        datetime applicationDate
        enum status
        text notes
        datetime statusChangedAt
        text rejectionReason
        datetime createdAt
        datetime updatedAt
    }
    
    INTERVIEW {
        int id PK
        int applicationId FK
        int interviewStepId FK
        int employeeId FK
        datetime interviewDate
        enum result
        int score
        text notes
        int duration
        datetime scheduledEndTime
        datetime actualEndTime
        datetime createdAt
        datetime updatedAt
    }
    
    EDUCATION {
        int id PK
        int candidateId FK
        string institution
        string title
        datetime startDate
        datetime endDate
    }
    
    WORK_EXPERIENCE {
        int id PK
        int candidateId FK
        string company
        string position
        string description
        datetime startDate
        datetime endDate
    }
    
    RESUME {
        int id PK
        int candidateId FK
        string filePath
        string fileType
        bigint fileSize
        datetime uploadDate
    }
```

---

## 🎯 Enumeraciones (ENUMs)

### 1. **PositionStatus**
Estado del ciclo de vida de una posición laboral.

| Valor | Descripción |
|-------|-------------|
| `DRAFT` | Posición en borrador, no publicada |
| `OPEN` | Posición activa y recibiendo aplicaciones |
| `CLOSED` | Posición cerrada, no acepta más aplicaciones |
| `ON_HOLD` | Posición pausada temporalmente |

**Uso:** `Position.status`

---

### 2. **ApplicationStatus**
Estado de una aplicación de candidato a una posición.

| Valor | Descripción |
|-------|-------------|
| `PENDING` | Aplicación recibida, pendiente de revisión |
| `IN_REVIEW` | Aplicación en proceso de evaluación inicial |
| `INTERVIEWING` | Candidato en proceso de entrevistas |
| `OFFER_EXTENDED` | Oferta de trabajo extendida al candidato |
| `HIRED` | Candidato contratado |
| `REJECTED` | Aplicación rechazada |
| `WITHDRAWN` | Candidato retiró su aplicación |

**Uso:** `Application.status`

---

### 3. **EmploymentType**
Tipo de contratación de la posición.

| Valor | Descripción |
|-------|-------------|
| `FULL_TIME` | Tiempo completo |
| `PART_TIME` | Tiempo parcial |
| `CONTRACT` | Contrato por proyecto |
| `TEMPORARY` | Temporal |
| `INTERNSHIP` | Pasantía/Internship |

**Uso:** `Position.employmentType`

---

### 4. **InterviewResult**
Resultado de una entrevista individual.

| Valor | Descripción |
|-------|-------------|
| `PENDING` | Entrevista programada, aún no realizada |
| `PASSED` | Candidato aprobó la entrevista |
| `FAILED` | Candidato no aprobó la entrevista |
| `NO_SHOW` | Candidato no asistió a la entrevista |
| `CANCELLED` | Entrevista cancelada |

**Uso:** `Interview.result`

---

### 5. **EmployeeRole**
Rol del empleado en el sistema ATS.

| Valor | Descripción |
|-------|-------------|
| `ADMIN` | Administrador del sistema con acceso completo |
| `RECRUITER` | Reclutador, gestiona candidatos y posiciones |
| `HIRING_MANAGER` | Gerente de contratación, toma decisiones finales |
| `INTERVIEWER` | Entrevistador, conduce entrevistas técnicas/culturales |
| `COORDINATOR` | Coordinador, programa y organiza entrevistas |

**Uso:** `Employee.role`

---

## 📊 Diccionario de Tablas

### **Tabla: `companies`**
Almacena información de las empresas que usan el sistema.

| Campo | Tipo | Nulo | Default | Descripción |
|-------|------|------|---------|-------------|
| `id` | INTEGER | No | autoincrement | **PK** - Identificador único |
| `name` | VARCHAR(255) | No | - | Nombre de la empresa |
| `website` | VARCHAR(255) | Sí | NULL | Sitio web corporativo |
| `industry` | VARCHAR(100) | Sí | NULL | Industria/sector (ej: "Technology", "Healthcare") |
| `size` | VARCHAR(50) | Sí | NULL | Tamaño de empresa (ej: "1-10", "50-200") |
| `logo` | VARCHAR(500) | Sí | NULL | URL del logo de la empresa |
| `createdAt` | TIMESTAMP | No | now() | Fecha de creación del registro |
| `updatedAt` | TIMESTAMP | No | now() | Fecha de última actualización |

**Relaciones:**
- **1:N** con `employees` (Una empresa tiene muchos empleados)
- **1:N** con `positions` (Una empresa ofrece muchas posiciones)

**Índices:**
- PK: `id`

---

### **Tabla: `employees`**
Empleados de las empresas que participan en el proceso de contratación.

| Campo | Tipo | Nulo | Default | Descripción |
|-------|------|------|---------|-------------|
| `id` | INTEGER | No | autoincrement | **PK** - Identificador único |
| `companyId` | INTEGER | No | - | **FK** - Referencia a `companies.id` |
| `name` | VARCHAR(100) | No | - | Nombre completo del empleado |
| `email` | VARCHAR(255) | No | - | **UK** - Email único del empleado |
| `role` | ENUM(EmployeeRole) | No | - | Rol del empleado en el sistema |
| `isActive` | BOOLEAN | No | true | Estado activo/inactivo del empleado |
| `createdAt` | TIMESTAMP | No | now() | Fecha de creación del registro |
| `updatedAt` | TIMESTAMP | No | now() | Fecha de última actualización |

**Relaciones:**
- **N:1** con `companies` (Muchos empleados pertenecen a una empresa)
- **1:N** con `interviews` (Un empleado conduce muchas entrevistas)

**Índices:**
- PK: `id`
- UK: `email`
- IDX: `companyId`
- IDX: `isActive`

**Constraints:**
- FK: `companyId` → `companies.id` (ON DELETE RESTRICT)

---

### **Tabla: `interview_types`**
Catálogo de tipos de entrevista disponibles (ej: Técnica, Cultural, HR).

| Campo | Tipo | Nulo | Default | Descripción |
|-------|------|------|---------|-------------|
| `id` | INTEGER | No | autoincrement | **PK** - Identificador único |
| `name` | VARCHAR(100) | No | - | **UK** - Nombre del tipo de entrevista |
| `description` | TEXT | Sí | NULL | Descripción detallada del tipo |

**Relaciones:**
- **1:N** con `interview_steps` (Un tipo se usa en muchos pasos)

**Índices:**
- PK: `id`
- UK: `name`

**Ejemplos de datos:**
- Technical Interview
- Cultural Fit Interview
- HR Screening
- Executive Interview
- Panel Interview

---

### **Tabla: `interview_flows`**
Define flujos de entrevista reutilizables (secuencias de pasos).

| Campo | Tipo | Nulo | Default | Descripción |
|-------|------|------|---------|-------------|
| `id` | INTEGER | No | autoincrement | **PK** - Identificador único |
| `description` | VARCHAR(255) | No | - | Descripción del flujo (ej: "Standard Tech Flow") |
| `createdAt` | TIMESTAMP | No | now() | Fecha de creación del registro |
| `updatedAt` | TIMESTAMP | No | now() | Fecha de última actualización |

**Relaciones:**
- **1:N** con `interview_steps` (Un flujo contiene muchos pasos)
- **1:N** con `positions` (Un flujo se asigna a muchas posiciones)

**Índices:**
- PK: `id`

---

### **Tabla: `interview_steps`**
Pasos individuales dentro de un flujo de entrevista (con orden).

| Campo | Tipo | Nulo | Default | Descripción |
|-------|------|------|---------|-------------|
| `id` | INTEGER | No | autoincrement | **PK** - Identificador único |
| `interviewFlowId` | INTEGER | No | - | **FK** - Referencia a `interview_flows.id` |
| `interviewTypeId` | INTEGER | No | - | **FK** - Referencia a `interview_types.id` |
| `name` | VARCHAR(100) | No | - | Nombre descriptivo del paso |
| `orderIndex` | INTEGER | No | - | Orden secuencial del paso (0, 1, 2, ...) |

**Relaciones:**
- **N:1** con `interview_flows` (Muchos pasos pertenecen a un flujo)
- **N:1** con `interview_types` (Muchos pasos usan un tipo)
- **1:N** con `interviews` (Un paso se realiza en muchas entrevistas)

**Índices:**
- PK: `id`
- IDX: `interviewFlowId`
- IDX: `interviewTypeId`
- IDX COMPUESTO: `(interviewFlowId, orderIndex)` - Para recuperar pasos ordenados

**Constraints:**
- FK: `interviewFlowId` → `interview_flows.id` (ON DELETE CASCADE)
- FK: `interviewTypeId` → `interview_types.id` (ON DELETE RESTRICT)

---

### **Tabla: `positions`**
Posiciones laborales abiertas por las empresas.

| Campo | Tipo | Nulo | Default | Descripción |
|-------|------|------|---------|-------------|
| `id` | INTEGER | No | autoincrement | **PK** - Identificador único |
| `companyId` | INTEGER | No | - | **FK** - Referencia a `companies.id` |
| `interviewFlowId` | INTEGER | No | - | **FK** - Flujo de entrevista asignado |
| `title` | VARCHAR(200) | No | - | Título de la posición (ej: "Senior Developer") |
| `description` | TEXT | No | - | Descripción breve de la posición |
| `status` | ENUM(PositionStatus) | No | DRAFT | Estado actual de la posición |
| `isVisible` | BOOLEAN | No | false | Visibilidad pública de la posición |
| `location` | VARCHAR(200) | No | - | Ubicación física o "Remote" |
| `jobDescription` | TEXT | Sí | NULL | Descripción detallada del trabajo |
| `requirements` | TEXT | Sí | NULL | Requisitos y cualificaciones necesarias |
| `responsibilities` | TEXT | Sí | NULL | Responsabilidades del puesto |
| `salaryMin` | DECIMAL(12,2) | Sí | NULL | Salario mínimo ofrecido |
| `salaryMax` | DECIMAL(12,2) | Sí | NULL | Salario máximo ofrecido |
| `employmentType` | ENUM(EmploymentType) | No | - | Tipo de empleo |
| `benefits` | TEXT | Sí | NULL | Beneficios adicionales |
| `companyDescription` | TEXT | Sí | NULL | Descripción de la empresa |
| `applicationDeadline` | TIMESTAMP | Sí | NULL | Fecha límite para aplicaciones |
| `contactInfo` | VARCHAR(255) | Sí | NULL | Información de contacto |
| `viewCount` | INTEGER | No | 0 | Contador de visualizaciones |
| `applicationCount` | INTEGER | No | 0 | Contador de aplicaciones recibidas |
| `isRemote` | BOOLEAN | No | false | Indica si es trabajo remoto |
| `experienceYears` | INTEGER | Sí | NULL | Años de experiencia requeridos |
| `createdAt` | TIMESTAMP | No | now() | Fecha de creación del registro |
| `updatedAt` | TIMESTAMP | No | now() | Fecha de última actualización |

**Relaciones:**
- **N:1** con `companies` (Muchas posiciones pertenecen a una empresa)
- **N:1** con `interview_flows` (Muchas posiciones usan un flujo)
- **1:N** con `applications` (Una posición recibe muchas aplicaciones)

**Índices:**
- PK: `id`
- IDX: `companyId`
- IDX: `interviewFlowId`
- IDX: `status`
- IDX COMPUESTO: `(companyId, status)` - Para filtrar posiciones por empresa

**Constraints:**
- FK: `companyId` → `companies.id` (ON DELETE RESTRICT)
- FK: `interviewFlowId` → `interview_flows.id` (ON DELETE RESTRICT)

---

### **Tabla: `candidates`**
Información básica de candidatos que aplican a posiciones.

| Campo | Tipo | Nulo | Default | Descripción |
|-------|------|------|---------|-------------|
| `id` | INTEGER | No | autoincrement | **PK** - Identificador único |
| `firstName` | VARCHAR(100) | No | - | Nombre del candidato |
| `lastName` | VARCHAR(100) | No | - | Apellido del candidato |
| `email` | VARCHAR(255) | No | - | **UK** - Email único del candidato |
| `phone` | VARCHAR(15) | Sí | NULL | Teléfono de contacto |
| `address` | VARCHAR(100) | Sí | NULL | Dirección |
| `createdAt` | TIMESTAMP | No | now() | Fecha de creación del registro |
| `updatedAt` | TIMESTAMP | No | now() | Fecha de última actualización |

**Relaciones:**
- **1:N** con `educations` (Un candidato tiene múltiples educaciones)
- **1:N** con `work_experiences` (Un candidato tiene múltiples experiencias)
- **1:N** con `resumes` (Un candidato puede subir múltiples CVs)
- **1:N** con `applications` (Un candidato envía múltiples aplicaciones)

**Índices:**
- PK: `id`
- UK: `email`
- IDX: `email` (para búsquedas rápidas)

---

### **Tabla: `educations`**
Historial educativo de candidatos.

| Campo | Tipo | Nulo | Default | Descripción |
|-------|------|------|---------|-------------|
| `id` | INTEGER | No | autoincrement | **PK** - Identificador único |
| `candidateId` | INTEGER | No | - | **FK** - Referencia a `candidates.id` |
| `institution` | VARCHAR(100) | No | - | Nombre de la institución educativa |
| `title` | VARCHAR(250) | No | - | Título o grado obtenido |
| `startDate` | TIMESTAMP | No | - | Fecha de inicio de estudios |
| `endDate` | TIMESTAMP | Sí | NULL | Fecha de finalización (NULL si en curso) |

**Relaciones:**
- **N:1** con `candidates` (Múltiples educaciones pertenecen a un candidato)

**Índices:**
- PK: `id`
- IDX: `candidateId`

**Constraints:**
- FK: `candidateId` → `candidates.id` (ON DELETE CASCADE)

---

### **Tabla: `work_experiences`**
Historial laboral de candidatos.

| Campo | Tipo | Nulo | Default | Descripción |
|-------|------|------|---------|-------------|
| `id` | INTEGER | No | autoincrement | **PK** - Identificador único |
| `candidateId` | INTEGER | No | - | **FK** - Referencia a `candidates.id` |
| `company` | VARCHAR(100) | No | - | Nombre de la empresa |
| `position` | VARCHAR(100) | No | - | Cargo desempeñado |
| `description` | VARCHAR(200) | Sí | NULL | Descripción de responsabilidades |
| `startDate` | TIMESTAMP | No | - | Fecha de inicio |
| `endDate` | TIMESTAMP | Sí | NULL | Fecha de finalización (NULL si actual) |

**Relaciones:**
- **N:1** con `candidates` (Múltiples experiencias pertenecen a un candidato)

**Índices:**
- PK: `id`
- IDX: `candidateId`

**Constraints:**
- FK: `candidateId` → `candidates.id` (ON DELETE CASCADE)

---

### **Tabla: `resumes`**
CVs subidos por candidatos.

| Campo | Tipo | Nulo | Default | Descripción |
|-------|------|------|---------|-------------|
| `id` | INTEGER | No | autoincrement | **PK** - Identificador único |
| `candidateId` | INTEGER | No | - | **FK** - Referencia a `candidates.id` |
| `filePath` | VARCHAR(500) | No | - | Ruta del archivo en el sistema |
| `fileType` | VARCHAR(50) | No | - | Tipo MIME (ej: "application/pdf") |
| `fileSize` | BIGINT | Sí | NULL | Tamaño del archivo en bytes |
| `uploadDate` | TIMESTAMP | No | - | Fecha de subida del archivo |

**Relaciones:**
- **N:1** con `candidates` (Múltiples CVs pertenecen a un candidato)

**Índices:**
- PK: `id`
- IDX: `candidateId`

**Constraints:**
- FK: `candidateId` → `candidates.id` (ON DELETE CASCADE)

---

### **Tabla: `applications`**
Aplicaciones de candidatos a posiciones específicas.

| Campo | Tipo | Nulo | Default | Descripción |
|-------|------|------|---------|-------------|
| `id` | INTEGER | No | autoincrement | **PK** - Identificador único |
| `positionId` | INTEGER | No | - | **FK** - Referencia a `positions.id` |
| `candidateId` | INTEGER | No | - | **FK** - Referencia a `candidates.id` |
| `applicationDate` | TIMESTAMP | No | now() | Fecha de aplicación |
| `status` | ENUM(ApplicationStatus) | No | PENDING | Estado actual de la aplicación |
| `notes` | TEXT | Sí | NULL | Notas internas sobre la aplicación |
| `statusChangedAt` | TIMESTAMP | No | now() | Última vez que cambió el status |
| `rejectionReason` | TEXT | Sí | NULL | Razón de rechazo si aplica |
| `createdAt` | TIMESTAMP | No | now() | Fecha de creación del registro |
| `updatedAt` | TIMESTAMP | No | now() | Fecha de última actualización |

**Relaciones:**
- **N:1** con `positions` (Múltiples aplicaciones para una posición)
- **N:1** con `candidates` (Múltiples aplicaciones de un candidato)
- **1:N** con `interviews` (Una aplicación tiene múltiples entrevistas)

**Índices:**
- PK: `id`
- IDX: `positionId`
- IDX: `candidateId`
- IDX: `status`
- IDX: `applicationDate`
- IDX COMPUESTO: `(positionId, status)` - Para filtrar aplicaciones por posición
- IDX COMPUESTO: `(candidateId, status)` - Para tracking de candidato

**Constraints:**
- FK: `positionId` → `positions.id` (ON DELETE CASCADE)
- FK: `candidateId` → `candidates.id` (ON DELETE RESTRICT)

---

### **Tabla: `interviews`**
Entrevistas individuales realizadas como parte de una aplicación.

| Campo | Tipo | Nulo | Default | Descripción |
|-------|------|------|---------|-------------|
| `id` | INTEGER | No | autoincrement | **PK** - Identificador único |
| `applicationId` | INTEGER | No | - | **FK** - Referencia a `applications.id` |
| `interviewStepId` | INTEGER | No | - | **FK** - Paso del flujo de entrevista |
| `employeeId` | INTEGER | No | - | **FK** - Entrevistador responsable |
| `interviewDate` | TIMESTAMP | No | - | Fecha y hora programada |
| `result` | ENUM(InterviewResult) | No | PENDING | Resultado de la entrevista |
| `score` | INTEGER | Sí | NULL | Puntuación (0-100) |
| `notes` | TEXT | Sí | NULL | Notas y feedback de la entrevista |
| `duration` | INTEGER | Sí | NULL | Duración en minutos |
| `scheduledEndTime` | TIMESTAMP | Sí | NULL | Hora de fin programada |
| `actualEndTime` | TIMESTAMP | Sí | NULL | Hora real de finalización |
| `createdAt` | TIMESTAMP | No | now() | Fecha de creación del registro |
| `updatedAt` | TIMESTAMP | No | now() | Fecha de última actualización |

**Relaciones:**
- **N:1** con `applications` (Múltiples entrevistas para una aplicación)
- **N:1** con `interview_steps` (Múltiples entrevistas usan un paso)
- **N:1** con `employees` (Múltiples entrevistas conducidas por un empleado)

**Índices:**
- PK: `id`
- IDX: `applicationId`
- IDX: `interviewStepId`
- IDX: `employeeId`
- IDX: `interviewDate`
- IDX: `result`
- IDX COMPUESTO: `(applicationId, interviewStepId)` - Para tracking de progreso

**Constraints:**
- FK: `applicationId` → `applications.id` (ON DELETE CASCADE)
- FK: `interviewStepId` → `interview_steps.id` (ON DELETE RESTRICT)
- FK: `employeeId` → `employees.id` (ON DELETE RESTRICT)

---

## 🔗 Relaciones entre Tablas

### Relaciones Principales

```
┌─────────────┐
│  COMPANY    │
└──────┬──────┘
       │
       ├──── 1:N ───► EMPLOYEE
       │
       └──── 1:N ───► POSITION ◄──── N:1 ──── INTERVIEW_FLOW
                          │                        │
                          │                        │
                          │                    1:N │
                          │                        ▼
                      1:N │              INTERVIEW_STEP ◄──── N:1 ──── INTERVIEW_TYPE
                          │                        │
                          │                    1:N │
                          ▼                        │
                    APPLICATION ◄──── N:1 ──── CANDIDATE
                          │                        │
                      1:N │                        │
                          │                    1:N │
                          │                        │
                          ▼                        ▼
                    INTERVIEW          EDUCATION / WORK_EXPERIENCE / RESUME
                          │
                          └──── N:1 ───► EMPLOYEE
```

### Cardinalidades Detalladas

| Tabla Origen | Relación | Tabla Destino | Descripción |
|--------------|----------|---------------|-------------|
| `companies` | 1:N | `employees` | Una empresa tiene muchos empleados |
| `companies` | 1:N | `positions` | Una empresa ofrece muchas posiciones |
| `interview_flows` | 1:N | `interview_steps` | Un flujo contiene muchos pasos |
| `interview_flows` | 1:N | `positions` | Un flujo se asigna a muchas posiciones |
| `interview_types` | 1:N | `interview_steps` | Un tipo se usa en muchos pasos |
| `positions` | 1:N | `applications` | Una posición recibe muchas aplicaciones |
| `candidates` | 1:N | `applications` | Un candidato envía muchas aplicaciones |
| `candidates` | 1:N | `educations` | Un candidato tiene múltiples educaciones |
| `candidates` | 1:N | `work_experiences` | Un candidato tiene múltiples experiencias |
| `candidates` | 1:N | `resumes` | Un candidato sube múltiples CVs |
| `applications` | 1:N | `interviews` | Una aplicación tiene múltiples entrevistas |
| `interview_steps` | 1:N | `interviews` | Un paso se realiza en múltiples entrevistas |
| `employees` | 1:N | `interviews` | Un empleado conduce múltiples entrevistas |

---

## ⚡ Índices y Optimizaciones

### Índices Simples por Tabla

#### `employees`
```sql
CREATE INDEX idx_employees_companyId ON employees(companyId);
CREATE INDEX idx_employees_email ON employees(email);
CREATE INDEX idx_employees_isActive ON employees(isActive);
CREATE UNIQUE INDEX uk_employees_email ON employees(email);
```

#### `positions`
```sql
CREATE INDEX idx_positions_companyId ON positions(companyId);
CREATE INDEX idx_positions_interviewFlowId ON positions(interviewFlowId);
CREATE INDEX idx_positions_status ON positions(status);
```

#### `interview_steps`
```sql
CREATE INDEX idx_interview_steps_interviewFlowId ON interview_steps(interviewFlowId);
CREATE INDEX idx_interview_steps_interviewTypeId ON interview_steps(interviewTypeId);
```

#### `applications`
```sql
CREATE INDEX idx_applications_positionId ON applications(positionId);
CREATE INDEX idx_applications_candidateId ON applications(candidateId);
CREATE INDEX idx_applications_status ON applications(status);
CREATE INDEX idx_applications_applicationDate ON applications(applicationDate);
```

#### `interviews`
```sql
CREATE INDEX idx_interviews_applicationId ON interviews(applicationId);
CREATE INDEX idx_interviews_interviewStepId ON interviews(interviewStepId);
CREATE INDEX idx_interviews_employeeId ON interviews(employeeId);
CREATE INDEX idx_interviews_interviewDate ON interviews(interviewDate);
CREATE INDEX idx_interviews_result ON interviews(result);
```

### Índices Compuestos (Optimización Especial)

#### Posiciones por Empresa y Estado
```sql
CREATE INDEX idx_positions_company_status ON positions(companyId, status);
```
**Uso:** Recuperar rápidamente todas las posiciones abiertas de una empresa específica.

#### Pasos de Entrevista Ordenados
```sql
CREATE INDEX idx_interview_steps_flow_order ON interview_steps(interviewFlowId, orderIndex);
```
**Uso:** Recuperar pasos de un flujo en orden secuencial eficientemente.

#### Aplicaciones por Posición y Estado
```sql
CREATE INDEX idx_applications_position_status ON applications(positionId, status);
```
**Uso:** Filtrar candidatos en un estado específico para una posición.

#### Aplicaciones por Candidato y Estado
```sql
CREATE INDEX idx_applications_candidate_status ON applications(candidateId, status);
```
**Uso:** Ver el estado de todas las aplicaciones de un candidato.

#### Progreso de Entrevistas
```sql
CREATE INDEX idx_interviews_application_step ON interviews(applicationId, interviewStepId);
```
**Uso:** Tracking del progreso del candidato en el flujo de entrevista.

### Índices de Unicidad

| Tabla | Campo(s) | Tipo | Propósito |
|-------|----------|------|-----------|
| `candidates` | `email` | UNIQUE | Evitar candidatos duplicados |
| `employees` | `email` | UNIQUE | Evitar empleados duplicados |
| `interview_types` | `name` | UNIQUE | Evitar tipos de entrevista duplicados |

---

## 🛡️ Reglas de Integridad

### Integridad Referencial (Foreign Keys)

#### ON DELETE Policies

| Relación | Tabla FK | Política | Razón |
|----------|----------|----------|-------|
| `company → employee` | `employees` | **RESTRICT** | No eliminar empresa si tiene empleados activos |
| `company → position` | `positions` | **RESTRICT** | No eliminar empresa si tiene posiciones activas |
| `position → application` | `applications` | **CASCADE** | Eliminar aplicaciones si se elimina la posición |
| `application → interview` | `interviews` | **CASCADE** | Eliminar entrevistas si se elimina la aplicación |
| `candidate → application` | `applications` | **RESTRICT** | Proteger datos históricos del candidato |
| `candidate → education` | `educations` | **CASCADE** | Eliminar educación si se elimina el candidato |
| `candidate → work_experience` | `work_experiences` | **CASCADE** | Eliminar experiencia si se elimina el candidato |
| `candidate → resume` | `resumes` | **CASCADE** | Eliminar CVs si se elimina el candidato |
| `interview_flow → interview_step` | `interview_steps` | **CASCADE** | Eliminar pasos si se elimina el flujo |
| `interview_flow → position` | `positions` | **RESTRICT** | No eliminar flujo si está en uso |
| `interview_type → interview_step` | `interview_steps` | **RESTRICT** | No eliminar tipo si está en uso |
| `interview_step → interview` | `interviews` | **RESTRICT** | No eliminar paso si hay entrevistas programadas |
| `employee → interview` | `interviews` | **RESTRICT** | No eliminar empleado con entrevistas asignadas |

### Validaciones de Negocio

#### Validaciones a Nivel de Aplicación

**Position:**
- `salaryMin` ≤ `salaryMax` (si ambos están definidos)
- `applicationDeadline` debe ser fecha futura
- `experienceYears` ≥ 0

**Interview:**
- `score` debe estar entre 0 y 100 (si está definido)
- `interviewDate` ≥ `application.applicationDate`
- `actualEndTime` ≥ `interviewDate` (si está definido)

**InterviewStep:**
- `orderIndex` ≥ 0
- No debe haber dos pasos con el mismo `orderIndex` en un `interviewFlowId`

**Application:**
- No permitir aplicaciones duplicadas (mismo `candidateId` + `positionId`)
- `applicationDate` ≤ `position.applicationDeadline` (si está definido)

### Campos Obligatorios vs Opcionales

#### Campos Obligatorios (NOT NULL)
- IDs primarios y foráneos
- Campos de negocio críticos (nombres, emails, fechas principales)
- Campos con valores por defecto (status, isActive, counts)

#### Campos Opcionales (NULL)
- Información complementaria (teléfono, dirección)
- Campos descriptivos extensos (benefits, companyDescription)
- Rangos salariales (pueden no estar definidos)
- Fechas de finalización (endDate en educación/experiencia activos)
- Campos de tracking opcional (score, duration, rejectionReason)

---

## 🎨 Consideraciones de Diseño

### 1. **Normalización Aplicada**

#### Tercera Forma Normal (3NF)
Todas las tablas cumplen con 3NF:
- ✅ Sin atributos multivaluados
- ✅ Dependencia funcional completa de la clave primaria
- ✅ No hay dependencias transitivas

#### Desnormalización Estratégica
Se aplicó desnormalización controlada en casos específicos:
- `Position.viewCount` y `Position.applicationCount`: Contadores para métricas rápidas
- `Application.statusChangedAt`: Timestamp de último cambio de estado para auditoría

### 2. **Optimización de Tipos de Datos**

#### Tipos Numéricos
- `INTEGER` para IDs y contadores
- `DECIMAL(12,2)` para salarios (precisión monetaria)
- `BIGINT` para tamaños de archivo (soporta archivos grandes)

#### Tipos de Texto
- `VARCHAR(n)` para campos con límite conocido (optimiza espacio)
- `TEXT` para contenido sin límite predecible (descripciones, notas)

#### Tipos Temporales
- `TIMESTAMP` para todas las fechas (incluye hora, zona horaria)
- `DateTime` en Prisma se mapea a `TIMESTAMP WITH TIME ZONE` en PostgreSQL

### 3. **Estrategia de Índices**

#### Índices en Claves Foráneas
Todos los campos FK tienen índices para optimizar JOINs.

#### Índices en Campos de Filtrado
Campos usados en cláusulas WHERE tienen índices:
- `status` (filtrado frecuente)
- `isActive` (filtrado de empleados activos)
- `email` (búsquedas de usuarios)

#### Índices en Campos de Ordenamiento
- `applicationDate` (ordenar por fecha)
- `interviewDate` (ordenar cronológicamente)
- `orderIndex` (orden de pasos de entrevista)

#### Índices Compuestos
Para queries complejas que filtran por múltiples columnas:
- `(companyId, status)` - Posiciones abiertas por empresa
- `(interviewFlowId, orderIndex)` - Pasos ordenados de un flujo

### 4. **Auditoría y Timestamps**

#### Tablas con Auditoría Completa
- `companies`, `employees`, `positions`, `applications`, `interviews`
- `interview_flows`

#### Campos de Auditoría
- `createdAt`: Registro de creación automático
- `updatedAt`: Actualización automática en cada cambio
- `statusChangedAt`: Tracking específico de cambios de estado

### 5. **Escalabilidad**

#### Preparado para Crecimiento
- Índices estratégicos para queries de alto volumen
- Cascadas controladas para evitar bloqueos
- Tipos de datos apropiados para grandes volúmenes

#### Consideraciones Futuras
- Particionamiento de tabla `applications` por `applicationDate`
- Particionamiento de tabla `interviews` por `interviewDate`
- Archivado de datos históricos (soft deletes)

### 6. **Seguridad y Privacidad**

#### Datos Sensibles
- Información personal de candidatos (email, phone, address)
- Información salarial
- Notas y feedback de entrevistas

#### Recomendaciones de Implementación
- Encriptar campos sensibles a nivel de aplicación
- Implementar RBAC basado en `Employee.role`
- Auditar accesos a datos de candidatos
- Implementar políticas de retención de datos

### 7. **Flexibilidad del Diseño**

#### Configuración Reutilizable
- `InterviewFlow` permite crear flujos reutilizables
- `InterviewType` como catálogo compartido
- `EmployeeRole` para control de acceso flexible

#### Extensibilidad
El diseño permite agregar fácilmente:
- Nuevos tipos de entrevista sin modificar estructura
- Nuevos flujos de entrevista sin código
- Nuevos estados en los enums (mediante migraciones)
- Campos adicionales en tablas (columnas opcionales)

---

## 📝 Notas Adicionales

### Convenciones de Nomenclatura

#### Tablas
- Nombres en plural (snake_case en DB, PascalCase en Prisma)
- Mapeo explícito con `@@map()`

#### Campos
- camelCase en Prisma
- snake_case en PostgreSQL
- IDs foráneas terminan en `Id` (ej: `companyId`)

#### Enums
- PascalCase para el enum
- UPPER_SNAKE_CASE para los valores

### Compatibilidad

#### Prisma Client
- Generación automática con `prisma generate`
- TypeScript type-safe
- Autocompletado completo en IDE

#### PostgreSQL
- Compatible con PostgreSQL 12+
- Uso de características modernas (DECIMAL, ENUM, TIMESTAMP)
- Sin dependencias de extensiones especiales

---

## 🚀 Siguientes Pasos

### Implementación
1. ✅ Schema Prisma definido
2. ⏳ Generar migración: `npx prisma migrate dev`
3. ⏳ Verificar en Prisma Studio: `npx prisma studio`
4. ⏳ Generar cliente: `npx prisma generate`

### Desarrollo
1. Crear servicios para cada entidad
2. Implementar validaciones de negocio
3. Desarrollar APIs RESTful/GraphQL
4. Implementar autenticación basada en roles

### Testing
1. Crear seed data para desarrollo
2. Tests unitarios de servicios
3. Tests de integración de APIs
4. Tests de integridad referencial

---

## 📚 Referencias

- [Prisma Documentation](https://www.prisma.io/docs)
- [PostgreSQL Data Types](https://www.postgresql.org/docs/current/datatype.html)
- [Database Normalization](https://en.wikipedia.org/wiki/Database_normalization)
- [Index Design Best Practices](https://www.postgresql.org/docs/current/indexes.html)

---

**Versión:** 1.0.0  
**Última Actualización:** Noviembre 2025  
**Autor:** AI4Devs Database Architecture Team

