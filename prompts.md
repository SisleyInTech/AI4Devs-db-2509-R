# Prompts Utilizados

**Herramienta utilizada:** Cursor AI con Claude Sonnet 4.5

---

### Prompt 1

```
Revisa la estructura del proyecto @README.md, como un arquitecto de datos experto en PostgreSQL y Prisma, necesito tu ayuda para completar el siguiente ejercicio:

**Objetivo del Ejercicio:**
Actualizar la base de datos para soportar el flujo completo de manejo de posiciones y procesos de entrevista. Debo convertir el Diagrama de Relación de Entidades (ERD) proporcionado en formato Mermaid a una estructura SQL optimizada, e implementarla usando migraciones de Prisma.
Tu misión en este ejercicio es actualizar la base de datos con las nuevas entidades que nos permitan operar el flujo completo de aplicación para diversas posiciones. Analiza la base de datos del código actual y el script SQL y expande la estructura de datos usando las migraciones de Prisma.

Recuerda aplicar buenas practicas, como la definición de Indices y la normalización de la base datos, ya que el ERD proporcionado no cuenta con ello.

**ERD a Implementar:**
ERD:

erDiagram
     COMPANY {
         int id PK
         string name
     }
     EMPLOYEE {
         int id PK
         int company_id FK
         string name
         string email
         string role
         boolean is_active
     }
     POSITION {
         int id PK
         int company_id FK
         int interview_flow_id FK
         string title
         text description
         string status
         boolean is_visible
         string location
         text job_description
         text requirements
         text responsibilities
         numeric salary_min
         numeric salary_max
         string employment_type
         text benefits
         text company_description
         date application_deadline
         string contact_info
     }
     INTERVIEW_FLOW {
         int id PK
         string description
     }
     INTERVIEW_STEP {
         int id PK
         int interview_flow_id FK
         int interview_type_id FK
         string name
         int order_index
     }
     INTERVIEW_TYPE {
         int id PK
         string name
         text description
     }
     CANDIDATE {
         int id PK
         string firstName
         string lastName
         string email
         string phone
         string address
     }
     APPLICATION {
         int id PK
         int position_id FK
         int candidate_id FK
         date application_date
         string status
         text notes
     }
     INTERVIEW {
         int id PK
         int application_id FK
         int interview_step_id FK
         int employee_id FK
         date interview_date
         string result
         int score
         text notes
     }

     COMPANY ||--o{ EMPLOYEE : employs
     COMPANY ||--o{ POSITION : offers
     POSITION ||--|| INTERVIEW_FLOW : assigns
     INTERVIEW_FLOW ||--o{ INTERVIEW_STEP : contains
     INTERVIEW_STEP ||--|| INTERVIEW_TYPE : uses
     POSITION ||--o{ APPLICATION : receives
     CANDIDATE ||--o{ APPLICATION : submits
     APPLICATION ||--o{ INTERVIEW : has
     INTERVIEW ||--|| INTERVIEW_STEP : consists_of
     EMPLOYEE ||--o{ INTERVIEW : conducts
 


**Requisitos Adicionales:**
1.  **Normalización:** Aplicar principios de normalización a la estructura del ERD (ej. eliminar atributos multivaluados o redundantes, refactorizar campos grandes si es apropiado).
2.  **Buenas Prácticas:** Definir índices para campos de búsqueda frecuentes y claves foráneas (FK) para mejorar el rendimiento. Usar tipos de datos apropiados para PostgreSQL y Prisma (ej. `DateTime` para fechas, `String` con longitud limitada o `Text` según el caso).
3.  **Implementación:** Generar:
    * Un *schema.prisma* actualizado.
    * Un script SQL de migración que refleje estos cambios y optimizaciones.
4.  **Flujo de Trabajo:** La implementación debe seguir el flujo estándar de **Prisma Migrations** (`npx prisma migrate dev`).

**Instrucciones:**
Genera una lista de tareas **acotadas, secuenciales y con dependencias claras** para completar el ejercicio. Cada tarea debe tener una descripción concisa. Indica explícitamente qué archivos deben ser modificados o creados.

Indícame las acciones que debo hacer para completar el ejercicio.
**NO** ejecutes ninguna acción todavía. Solo genera la lista de tareas. Yo te indicaré, paso a paso, qué tarea ejecutar a continuación.
```

---


## Respuesta inicial — TAREAS A EJECUTAR

### **LISTA DE TAREAS PARA IMPLEMENTAR EL ERD**

#### **Análisis del Estado Actual:**
- **Schema existente:** Tiene 4 tablas (`Candidate`, `Education`, `WorkExperience`, `Resume`)
- **Requerimiento:** Agregar 8 nuevas entidades para manejar el flujo completo de posiciones y entrevistas
- **Enfoque:** Mantener las tablas existentes, expandir el modelo y aplicar normalización e índices

---

#### **TAREA 1: Análisis y Planificación del Schema**
**Descripción:** Analizar el ERD proporcionado e identificar mejoras de normalización, tipos de datos óptimos para PostgreSQL/Prisma, e índices necesarios.

**Archivos involucrados:** Ninguno (análisis conceptual)

**Consideraciones:**
- Normalizar el campo `status` en tablas `Position`, `Application` usando enums
- Normalizar `employment_type` en `Position` usando enum
- Agregar índices en FKs y campos de búsqueda frecuente (`email`, `status`, `application_date`, `interview_date`)
- Usar tipos apropiados: `DateTime` para fechas, `Decimal` para salarios, `String` limitado vs `Text`
- Agregar constraints de unicidad donde aplique (ej. `email` en `Employee`)
- Considerar campos de auditoría (`createdAt`, `updatedAt`) en tablas principales

---

#### **TAREA 2: Actualizar el Schema de Prisma**
**Descripción:** Modificar el archivo `schema.prisma` agregando las 8 nuevas entidades con:
- Relaciones correctas según el ERD
- Tipos de datos optimizados para PostgreSQL
- Índices en FKs y campos de búsqueda
- Enums para campos con valores predefinidos
- Constraints de unicidad
- Campos de auditoría (timestamps)

**Archivos a modificar:**
- `backend/prisma/schema.prisma`

**Modelos a agregar:**
1. `Company` - tabla principal de empresas
2. `Employee` - empleados vinculados a `Company`
3. `InterviewType` - catálogo de tipos de entrevista
4. `InterviewFlow` - flujos de entrevista
5. `InterviewStep` - pasos dentro de un flujo (con ordenamiento)
6. `Position` - posiciones ofertadas por `Company`
7. `Application` - aplicaciones de `Candidate` a `Position`
8. `Interview` - entrevistas realizadas dentro de una `Application`

**Enums a crear:**
- `PositionStatus`: OPEN, CLOSED, ON_HOLD, DRAFT
- `ApplicationStatus`: PENDING, IN_REVIEW, INTERVIEW, OFFER, REJECTED, HIRED
- `EmploymentType`: FULL_TIME, PART_TIME, CONTRACT, TEMPORARY, INTERNSHIP
- `InterviewResult`: PENDING, PASSED, FAILED, NO_SHOW

**Índices a agregar:**
- `@@index` en todas las FKs
- `@@index` en campos de búsqueda frecuente (`status`, fechas, `email`)
- `@unique` en emails de `Employee`
- `@@index` compuesto en `InterviewStep` para (`interview_flow_id`, `order_index`)

---

#### **TAREA 3: Generar la Migración de Prisma**
**Descripción:** Ejecutar el comando de Prisma para generar la migración basada en los cambios del schema.

**Comando a ejecutar:**
```bash
cd backend
npx prisma migrate dev --name add_complete_interview_flow_system
```

**Archivos que se crearán:**
- `backend/prisma/migrations/[timestamp]_add_complete_interview_flow_system/migration.sql`

**Resultado esperado:** 
- Archivo SQL de migración con CREATE TABLE para todas las nuevas entidades
- Creación de enums en PostgreSQL
- Creación de índices y constraints
- Actualización del Prisma Client

---

#### **TAREA 4: Revisar y Validar el SQL de Migración**
**Descripción:** Abrir y revisar el archivo SQL generado para verificar que:
- Las tablas tengan los tipos de datos correctos
- Los índices estén presentes
- Las FKs tengan ON DELETE y ON UPDATE apropiados
- Los enums estén definidos correctamente
- No haya errores de sintaxis

**Archivos a revisar:**
- `backend/prisma/migrations/[timestamp]_add_complete_interview_flow_system/migration.sql`

**Validaciones:**
- Verificar tipos de datos (DECIMAL para salarios, TIMESTAMP para fechas, VARCHAR con límites apropiados)
- Confirmar que índices estén en FKs y campos de búsqueda
- Revisar que las relaciones cascada sean apropiadas (ej. ON DELETE CASCADE vs RESTRICT)

---

#### **TAREA 5: Aplicar la Migración a la Base de Datos**
**Descripción:** La migración ya se aplica automáticamente con `prisma migrate dev`, pero verificar que se aplicó correctamente.

**Validación:**
```bash
cd backend
npx prisma studio
```

**Resultado esperado:**
- Poder ver todas las nuevas tablas en Prisma Studio
- Verificar la estructura de las tablas
- Confirmar que las relaciones están correctas

---

#### **TAREA 6: Generar el Cliente de Prisma Actualizado**
**Descripción:** Regenerar el Prisma Client con los nuevos modelos (esto ya se hace automáticamente con `migrate dev`, pero puede ejecutarse explícitamente si es necesario).

**Comando (opcional):**
```bash
cd backend
npx prisma generate
```

**Archivos afectados:**
- `node_modules/.prisma/client/` (generado automáticamente)

**Resultado esperado:**
- El Prisma Client incluye los nuevos modelos
- Autocompletado disponible en TypeScript para las nuevas entidades

---

#### **TAREA 7: Documentar las Mejoras Aplicadas**
**Descripción:** Crear un documento que explique las decisiones de diseño, normalizaciones aplicadas, índices agregados y razón de cada uno.

**Archivo a crear:**
- `backend/prisma/DATABASE_DESIGN.md` o agregar sección en `README.md`

**Contenido del documento:**
- **Normalización aplicada:** Uso de enums para campos categóricos
- **Índices agregados:** Lista de índices y su justificación
- **Tipos de datos:** Decisiones sobre VARCHAR vs TEXT, uso de DECIMAL, etc.
- **Relaciones:** Explicación de cardinalidades y constraints
- **Campos de auditoría:** `createdAt` y `updatedAt` en modelos principales

---

#### **TAREA 8: Crear Datos de Prueba (Seed) - OPCIONAL**
**Descripción:** Crear un script de seed para popular la base de datos con datos de prueba que permitan validar el flujo completo.

**Archivo a crear:**
- `backend/prisma/seed.ts`

**Datos de prueba a incluir:**
- 2 Companies
- 3-4 Employees por company
- 2-3 InterviewTypes
- 2 InterviewFlows con sus InterviewSteps
- 3-4 Positions
- Algunos Candidates (ya existen)
- Algunas Applications
- Algunas Interviews

**Script de package.json a agregar:**
```json
"prisma": {
  "seed": "ts-node prisma/seed.ts"
}
```

---

### **RESUMEN DE DEPENDENCIAS:**

```
Tarea 1 (Análisis)
    ↓
Tarea 2 (Modificar schema.prisma)
    ↓
Tarea 3 (Generar migración)
    ↓
Tarea 4 (Revisar SQL)
    ↓
Tarea 5 (Aplicar migración) → Ya aplicada en Tarea 3
    ↓
Tarea 6 (Generar cliente) → Ya ejecutada en Tarea 3
    ↓
Tarea 7 (Documentar)
    ↓
Tarea 8 (Seed - OPCIONAL)
```

---

### Prompt 2

```
Ejecuta la tarea 1
```

---

### Prompt 3

```
Ejecuta la Tarea 2 y ten en cuenta las mejoras identificadas en el análisis anterior, actualiza los archivos y genera un .md explicando el diagrama tipo diccionario de datos
```

---

### Prompt 4

```
Ejecuta la tarea 4 y la 7
```

---

### Prompt 5

```
Recuerda actuar como un arquitecto de datos senior experto en PostgreSQL y Prisma, necesito que valides si la implementación que ya completé cumple exactamente con los requerimientos del ejercicio, no generes documentación, solo quiero una respuesta breve, en caso negativo especifica que pasos debo realizar.
```

---

### Prompt 6

```
Recolecta todos mis prompts + la primera respuesta de tareas ejecutables.
Genera un archivo prompts.md con solo los siguientes elementos:

1. **Todos los prompts exactos** que yo he escrito en este chat relacionados con este ejercicio, incluido este.
   * Deben colocarse en orden cronológico con un formato adecuado.

2. **La primera respuesta que generaste con la sección "TAREAS A EJECUTAR"**, únicamente esa parte.
   * No incluyas otras respuestas posteriores.
   * Colocarla debajo de los prompts, con un encabezado `## Respuesta inicial — TAREAS A EJECUTAR`
   * Conservar texto  tal cual.

3. El documento debe contener solo:
   * Título
   * Herramienta usada
   * Sección: "Prompts utilizados"
   * Sección: "Respuesta inicial — TAREAS A EJECUTAR"
   * Nada más.

**IMPORTANTE:**
No inventes nada. No completes nada. No reescribas nada.
Simplemente **recopila y organiza** lo ya existente en este chat.
Solo quiero que generes el **contenido final del archivo**.
```

---
