# 🌀 CoreSphere

**CoreSphere** es una plataforma **enterprise** de gestión de personas — una fusión moderna entre **HiBob** y **Workday** — construida con **microservicios, DDD, CQRS y arquitectura event-driven (RabbitMQ)**.  
Su diseño permite **multicloud**, **multi-tenant**, **seguridad avanzada**, y **extensibilidad por dominios** (RRHH, nómina, beneficios, analítica, entre otros).

> 🎯 **Objetivo:** ofrecer la usabilidad de *HiBob* con la robustez y escalabilidad de *Workday*.

---

## ✨ Características principales

- Arquitectura **event-driven** (RabbitMQ) y **API-first** (REST/JSON).
- **Multi-tenant** con RLS en PostgreSQL (`tenant_id`).
- **Multicloud** por dominio (AWS, Azure, GCP) aprovechando fortalezas de cada proveedor.
- **Seguridad empresarial**: OAuth2/OIDC, JWT, RBAC/ABAC (OPA), auditoría y cifrado KMS.
- Observabilidad con **OpenTelemetry**, **Prometheus**, **Grafana** y **Loki**.
- **CI/CD** con GitHub Actions y **IaC** con Terraform + Helm.
- Diseño **Clean Architecture + DDD** compatible con **Nx / Turborepo**.

---

## 🧱 Arquitectura (vista de contenedores)

```
[Clientes] Web / Mobile
       │
       ▼
   API Gateway (REST / GraphQL)
       │
       ├── Auth (SSO, OAuth2, JWT)
       ├── HR Core (Empleados, OrgChart)
       ├── Benefits (Vacaciones / Permisos)
       ├── Payroll (Nómina)
       ├── Performance (OKRs, 360)
       ├── Rewards (Kudos / BluePoints)
       ├── Timesheets (Horas / Proyectos)
       ├── Learning Hub (Cursos, Paths)
       ├── Mentorships (Matching)
       ├── Career Hub (Vacantes internas)
       ├── Asset Mgmt (Dispositivos)
       ├── Workspace Mgmt (Reservas)
       ├── Travel & Expenses (Viajes)
       ├── Analytics (KPIs, BI)
       ├── Notification (Email, Slack, SMS)
       └── Integration Hub (ERP, Calendarios, LMS)
```

---

## 🧩 Módulos y tecnologías

| Módulo | Lenguaje / Framework | Nube | Descripción |
|--------|----------------------|------|--------------|
| **api-gateway** | Node.js (NestJS) | AWS | Enrutamiento, rate limit, auth middleware |
| **auth** | Node.js (NestJS) | AWS | SSO, JWT, RBAC, tenants |
| **hr-core** | Node.js (NestJS) | AWS | Empleados, organigrama, perfiles |
| **benefits** | Node.js (NestJS) | Azure | Vacaciones, permisos, políticas |
| **payroll** | Java (Spring Boot/Batch) | Azure | Nómina, impuestos, recibos |
| **performance** | Node.js (NestJS) | AWS | Evaluaciones, OKRs, feedback |
| **rewards** | Node.js (NestJS) | AWS | Kudos, puntos, canjes |
| **timesheets** | Node.js (NestJS) | GCP | Registro de horas y aprobaciones |
| **learning-hub** | Python (FastAPI) | GCP | Cursos, paths, analítica de aprendizaje |
| **mentorships** | Node.js (NestJS) | GCP | Mentorías, matching, sesiones |
| **career-hub** | Node.js (NestJS) | AWS | Vacantes internas, movilidad laboral |
| **asset-management** | Go (Fiber/Echo) | Azure | Equipos, tickets, mantenimiento |
| **workspace-management** | Node.js (NestJS) | Azure | Reservas de salas y escritorios |
| **travel-expenses** | Node.js (NestJS) + Vision AI | GCP | Viajes, reembolsos, OCR |
| **analytics** | Python (FastAPI + Airflow/dbt) | GCP | KPIs, BI, forecasting |
| **notification** | Node.js (NestJS) | AWS | Correo, Slack, SMS, webhooks |
| **integration-hub** | Go o Node.js (NestJS) | Azure | Conectores ERP / LMS / ATS |

---

## ☁️ Distribución multicloud

| Proveedor | Módulos principales |
|------------|---------------------|
| **AWS** | api-gateway, auth, hr-core, performance, rewards, career-hub, notification |
| **Azure** | payroll, benefits, asset-management, workspace-management, integration-hub |
| **GCP** | analytics, learning-hub, mentorships, travel-expenses, timesheets |

---

## 🗂️ Estructura del repositorio

```
coresphere/
├── apps/
│   ├── auth/
│   ├── hr-core/
│   ├── payroll/
│   ├── analytics/
│   └── ...
│
├── libs/
│   ├── shared/
│   ├── events/
│   ├── security/
│   ├── infra/
│   ├── audit/
│   ├── logging/
│   ├── telemetry/
│   └── config/
│
├── deploy/
│   ├── docker/
│   ├── k8s/
│   ├── helm/
│   └── terraform/
│
├── docs/
│   ├── architecture/
│   ├── adr/
│   └── api-specs/
│
├── scripts/
│   ├── seed/
│   ├── migrate/
│   └── tools/
│
├── tests/
│   ├── contract-tests/
│   ├── integration-tests/
│   └── smoke-tests/
│
└── .github/workflows/
```

---

## 🔌 Contratos de eventos (RabbitMQ)

- **HR** → `EmployeeHired`, `EmployeeUpdated`, `EmployeeTerminated`
- **TimeOff** → `TimeOffRequested`, `TimeOffApproved`
- **Payroll** → `PayrollProcessed`
- **Performance** → `GoalCreated`, `PerformanceReviewCompleted`
- **Rewards** → `KudosSent`, `RewardRedeemed`
- **Learning** → `CourseAssigned`, `CourseCompleted`
- **Mentorships** → `MentorshipMatched`
- **Careers** → `JobCreated`, `InternalApplicationSubmitted`
- **Assets** → `DeviceAssigned`, `DeviceDamagedReported`
- **Travel** → `TravelRequested`, `ExpenseApproved`

---

## 🧠 Estándares de desarrollo

- DTOs: PascalCase  
- Entidades: PascalCase  
- Eventos: `EntityActionEvent` (ej. `EmployeeCreatedEvent`)  
- Casos de uso: `VerbEntityHandler` (ej. `CreateEmployeeHandler`)  
- APIs: `/v1/...`  
- Headers: `X-Tenant-Id`, `X-Request-Id`, `X-User-Id`  
- Idempotencia: `Idempotency-Key` en POST  
- Errores: JSON `{ code, message, details }`  
- Tests: Jest, JUnit, pytest, Go testing  
- Observabilidad: OTEL traces + metrics + logs  

---

## 🚀 Quickstart

```bash
# 1️⃣ Clonar el monorepo
git clone https://github.com/tu-org/coresphere.git
cd coresphere

# 2️⃣ Iniciar dependencias base
docker compose -f deploy/docker/compose.dev.yml up -d

# 3️⃣ Instalar dependencias del servicio auth
cd apps/auth
npm install
npm run start:dev
```

---

## 🔐 Seguridad

- OAuth2/OIDC (Keycloak o Cognito)  
- JWT rotatorios (Redis blacklist)  
- RBAC/ABAC (OPA/Styra)  
- TLS obligatorio en tránsito  
- Auditoría WORM (Write-Once Read-Many)  

---

## 📈 Observabilidad

- **Prometheus** → métricas de rendimiento  
- **Grafana** → paneles de KPIs  
- **Loki** → logs centralizados  
- **Jaeger** → trazabilidad distribuida  

---

## 🧭 Roadmap

1. **Fase 1:** Monorepo + Auth + HR Core  
2. **Fase 2:** Benefits + Rewards + Notification  
3. **Fase 3:** Payroll + Performance + Career Hub  
4. **Fase 4:** Learning Hub + Analytics + Mentorships  
5. **Fase 5:** Asset Mgmt + Workspace + Travel + Integrations  

---

## 🤝 Contribución

1. Usar **Conventional Commits** (`feat:`, `fix:`, `refactor:` …)  
2. Abrir PR con cobertura de tests >80%  
3. Documentar Swagger por módulo (`/docs`)  
4. Revisiones por pares y análisis de seguridad (SCA)  

---

## 📄 Licencia

MIT (o la que determine la organización).

---

> _CoreSphere – el nuevo núcleo inteligente de la gestión humana._
