# Tempo — Project Guide for Claude

## Qué es Tempo

Tempo es una herramienta de gestión de deadlines diseñada para equipos y cohortes de **30X Escuela de Negocios**. Permite a founders, mentores y facilitadores centralizar entregables, recibir alertas inteligentes por WhatsApp y email, y mantener a todos los equipos sincronizados.

**Audiencia objetivo:** Founders, operadores y ejecutivos de cohortes 30X en Latinoamérica.
**Idioma principal del producto:** Español (es_MX), con soporte futuro pt_BR.
**Tono:** Aspiracional, directo, orientado a resultados. Alineado con el lenguaje de 30X: "Los que construyen no se retrasan."

---

## Estado actual del proyecto

- [x] Landing page (`index.html`) — completada y adaptada al contexto 30X
- [ ] Backend — en planificación, pendiente de ejecución por sprints

---

## Stack tecnológico definido

| Capa | Tecnología | Notas |
|---|---|---|
| API | Node.js + TypeScript + Fastify | Validación por JSON Schema, OpenAPI automático |
| Base de datos | PostgreSQL via Supabase | RLS multi-tenant, real-time, dashboard incluido |
| Cache + Queue | Redis via Upstash + BullMQ | Serverless Redis, billing por petición |
| WhatsApp | Meta Cloud API (directo) | Sin intermediarios, ~$0.015/conversación LATAM |
| Email | Resend + React Email | Templates como componentes React en el repo |
| Hosting | Railway.app | Deploy desde GitHub, sin DevOps manual |
| Monitoreo | Better Stack (logs) + Sentry (errores) | Free tier cubre el arranque |
| Pagos | Stripe | Subscriptions por plan: Cohorte / Operadores / Empresas 30X |

---

## Arquitectura del sistema

```
Cliente Web (Next.js)
        │ HTTPS + JWT
        ▼
Fastify API Gateway  (/v1/*)
        │
        ├── Auth Service        → JWT RS256, refresh token rotation, Google OAuth
        ├── Core Domain         → Teams, Tasks, Deadlines, Cohorts, Milestones
        ├── Integration Service → Slack, Notion, Google Calendar
        └── Notification Orchestrator → BullMQ jobs, deduplicación, canal por preferencia
                │
        PostgreSQL (Supabase)
                │
        Redis / BullMQ (Upstash)
                │
        ┌───────┴────────┐
        ▼                ▼
Meta Cloud API      Resend
(WhatsApp)          (Email)
```

### Flujo de notificación de deadline

1. Tarea creada/actualizada → escribe en PostgreSQL → encola job en BullMQ
2. Worker calcula ventanas: 24h antes, 1h antes, al vencimiento
3. Cron cada 5 minutos despacha notificaciones con estado `pending`
4. WhatsApp/Email reciben el mensaje con idempotency key
5. Webhooks de entrega actualizan `notification_events.status` en DB
6. Si falla: retry con backoff exponencial (5min → 30min → 2h), fallback a email tras 3 intentos

---

## Schema de base de datos (entidades clave)

### users
```sql
id              uuid PRIMARY KEY DEFAULT gen_random_uuid()
email           text UNIQUE NOT NULL
phone_e164      text UNIQUE          -- formato +521XXXXXXXXXX para WhatsApp
full_name       text NOT NULL
timezone        text NOT NULL DEFAULT 'America/Mexico_City'
locale          text NOT NULL DEFAULT 'es'
password_hash   text
google_id       text UNIQUE
created_at      timestamptz DEFAULT now()
```

### organizations
```sql
id              uuid PRIMARY KEY
name            text NOT NULL        -- ej. "30X Escuela de Negocios"
country_code    text NOT NULL        -- 'MX' | 'CO' | 'AR' | 'BR'
plan            text NOT NULL DEFAULT 'free'
stripe_customer_id text
```

### cohorts
```sql
id              uuid PRIMARY KEY
organization_id uuid REFERENCES organizations(id)
name            text NOT NULL        -- ej. "Cohorte 14 - Growth 2026"
program_type    text                 -- 'ventas' | 'growth' | 'ia' | 'inversion_ejecutiva'
start_date      date NOT NULL
end_date        date NOT NULL
```

### teams
```sql
id              uuid PRIMARY KEY
name            text NOT NULL
slug            text UNIQUE NOT NULL
cohort_id       uuid REFERENCES cohorts(id)
plan            text NOT NULL DEFAULT 'free'
```

### memberships
```sql
id              uuid PRIMARY KEY
user_id         uuid REFERENCES users(id)
team_id         uuid REFERENCES teams(id)
role            text NOT NULL  -- 'founder' | 'mentor' | 'facilitator' | 'admin'
UNIQUE(user_id, team_id)
```

### tasks
```sql
id              uuid PRIMARY KEY
team_id         uuid REFERENCES teams(id)
milestone_id    uuid REFERENCES milestones(id)
title           text NOT NULL
status          text NOT NULL DEFAULT 'pending'
  -- 'pending' | 'in_progress' | 'submitted' | 'approved' | 'rejected'
priority        text NOT NULL DEFAULT 'medium'  -- 'low' | 'medium' | 'high' | 'critical'
due_at          timestamptz NOT NULL
created_by      uuid REFERENCES users(id)
```

### notification_events
```sql
id              uuid PRIMARY KEY
user_id         uuid REFERENCES users(id)
task_id         uuid REFERENCES tasks(id)
type            text  -- 'deadline_24h' | 'deadline_1h' | 'task_assigned' | 'weekly_digest'
channel         text  -- 'whatsapp' | 'email' | 'slack'
status          text DEFAULT 'pending'  -- 'pending' | 'sent' | 'delivered' | 'read' | 'failed'
scheduled_at    timestamptz NOT NULL
idempotency_key text UNIQUE NOT NULL
retry_count     integer DEFAULT 0
```

### integrations
```sql
id              uuid PRIMARY KEY
team_id         uuid REFERENCES teams(id)
provider        text  -- 'google_calendar' | 'notion' | 'slack'
access_token    text  -- cifrado a nivel de aplicación
config          jsonb
is_active       boolean DEFAULT true
UNIQUE(team_id, provider)
```

**Índices críticos:**
- `tasks(team_id, status, due_at)` — query principal del dashboard
- `notification_events(scheduled_at, status)` — despacho del cron
- `memberships(user_id, team_id)` — verificación de permisos

---

## Roadmap por Sprints

> Cada sprint = 2 semanas. Total: 16 semanas (4 meses).

---

### Sprint 1 — Semanas 1–2: Fundación y Autenticación

**Objetivo:** API funcional con registro, login y gestión de equipos.

Entregables:
- Scaffold: Fastify + TypeScript + Zod + estructura de módulos
- Schema PostgreSQL: `users`, `teams`, `memberships`, `organizations`, `cohorts`
- RLS policies en Supabase por rol
- Auth module: email/password + JWT RS256 (15min) + refresh tokens rotados (30 días)
- Google OAuth (login con cuenta Google Workspace)
- Middleware de roles: founder, mentor, facilitator, admin
- Pipeline de deploy en Railway desde GitHub
- Prefijo `/v1/` en todas las rutas desde el inicio

**Definition of Done:** Un usuario puede registrarse, hacer login con Google, crear un equipo e invitar a otro usuario con un rol específico.

---

### Sprint 2 — Semanas 3–4: Motor de Tareas y Deadlines

**Objetivo:** El producto core — tareas, deadlines y estructura de cohortes.

Entregables:
- Tablas: `tasks`, `milestones`, `task_assignments`
- CRUD completo de tareas con validación estricta
- Máquina de estados: `pending → in_progress → submitted → approved / rejected`
- Manejo de timezones: almacenar en UTC, mostrar en timezone del usuario (librería `luxon`)
- Creación masiva de tareas por milestone de cohorte (templates)
- Filtros y paginación: por equipo, estado, fecha, asignado
- **Acción paralela:** Diseñar y someter templates de WhatsApp a Meta para aprobación

**Definition of Done:** Un facilitador puede crear un set de milestones para una cohorte, asignarlo a founders, y ver el estado de cada equipo.

---

### Sprint 3 — Semanas 5–6: Infraestructura de Notificaciones

**Objetivo:** Entrega confiable de notificaciones por WhatsApp y email.

Entregables:
- BullMQ configurado sobre Upstash Redis
- Notification Orchestrator Service
- Integración Meta Cloud API (WhatsApp):
  - Envío de templates aprobados
  - Verificación de firma HMAC en webhooks
  - Tracking de entrega: sent → delivered → read → failed
- Integración Resend (Email):
  - Templates en React Email: `DeadlineReminder24h`, `DeadlineReminder1h`, `TaskAssigned`, `WeeklyDigest`, `TeamInvitation`, `Welcome`
  - DKIM + DMARC + SPF configurados para el dominio
- Preferencias de notificación por usuario (opt-in por canal y tipo)
- Log completo en `notification_events`
- Deduplicación por `idempotency_key`
- Quiet hours: no enviar entre 10pm–7am en la timezone del usuario
- Retry con backoff exponencial: 5min → 30min → 2h, fallback a email tras 3 fallos
- Flujo de opt-in WhatsApp (requerido por política de Meta)

**Definition of Done:** Cuando un deadline está a 24h, el usuario asignado recibe WhatsApp y email con el recordatorio.

---

### Sprint 4 — Semanas 7–8: Dashboard Multi-equipo y Permisos

**Objetivo:** Mentores y facilitadores con visibilidad cruzada de cohortes.

Entregables:
- Enforcement completo de RLS por rol en PostgreSQL
- Endpoint de overview de cohorte (todos los equipos, para facilitadores)
- Aggregación de progreso por cohorte
- Panel de admin: gestión de usuarios, equipos, billing
- Audit log de operaciones sensibles (cambios de rol, eliminaciones)

**Definition of Done:** Un facilitador ve el estado de deadline de todos sus equipos en una sola llamada. Un founder no puede ver las tareas de otro equipo.

---

### Sprint 5 — Semanas 9–10: Google Calendar y Notion

**Objetivo:** Sync bidireccional con las herramientas que ya usan los equipos 30X.

Entregables:
- Google Calendar OAuth: publicar deadlines como eventos, sincronizar actualizaciones
- Notion API: pull de entregables desde databases de Notion, push de status a Notion
- Webhook receiver para cambios en Google y Notion
- Tabla `integrations` con tokens cifrados a nivel de aplicación
- Job de sync en background cada 15 minutos para integraciones activas

**Definition of Done:** Al actualizar un deadline en Tempo, el evento en Google Calendar del usuario se actualiza automáticamente.

---

### Sprint 6 — Semanas 11–12: Slack y Digests

**Objetivo:** Notificaciones a nivel de canal y reportes programados.

Entregables:
- Slack OAuth app installation flow
- Incoming webhooks por canal de equipo (reminders, cambios de estado)
- Slash command `/tempo status` para consultar deadlines del equipo
- Digest semanal: lunes 8am en timezone del usuario — resumen de deadlines de la semana
- Opción de digest diario para periodos de alta urgencia (semanas de inmersión)
- Configuración de preferencias de digest por usuario y equipo

**Definition of Done:** Cada canal de Slack de cohorte recibe el digest del lunes. Los miembros reciben recordatorio personal por WhatsApp 24h antes de sus tareas.

---

### Sprint 7 — Semanas 13–14: Observabilidad y Confiabilidad

**Objetivo:** Producto production-grade antes del lanzamiento público.

Entregables:
- Structured logging con correlation IDs via Better Stack (Logtail)
- Error tracking via Sentry
- Health check endpoints + uptime monitoring
- Auditoría de queries PostgreSQL, índices faltantes identificados en uso real
- Dead letter queue: notificaciones fallidas alertan al equipo vía Slack
- Rate limiting: 120 req/min por usuario, 10 req/min en endpoints de notificación
- Benchmarks: top 10 endpoints bajo 200ms de respuesta

**Definition of Done:** El equipo tiene visibilidad de todos los errores, las notificaciones fallidas se reintentan y alertan, y los endpoints críticos están dentro del SLA de 200ms.

---

### Sprint 8 — Semanas 15–16: Billing, Onboarding y Lanzamiento

**Objetivo:** Capa de monetización y experiencia de onboarding lista para lanzamiento.

Entregables:
- Stripe integration: subscriptions vinculadas a tamaño de equipo/cohortes
- Webhook handlers de Stripe: subscription created, cancelled, payment failed
- Feature flags por plan:
  - **Cohorte (gratis):** email only, hasta 10 miembros, 50 deadlines
  - **Operadores ($12/usuario/mes):** WhatsApp + integraciones, ilimitado
  - **Empresas 30X (custom):** SSO/SAML, SLA, API personalizada
- Onboarding API guiado: crear equipo → invitar → primer milestone
- Library de templates: Lean Canvas, Business Model Canvas, Investor Deck, Sales Playbook, Growth Playbook
- Documentación OpenAPI auto-generada (Swagger UI en `/docs`)

**Definition of Done:** Una nueva cohorte puede registrarse, configurar su equipo, invitar a founders y tener notificaciones activas en menos de 15 minutos.

---

## Acciones críticas — Iniciar desde el Día 1

Estos ítems tienen tiempos de espera externos y bloquean sprints posteriores. Deben iniciarse en paralelo con el Sprint 1.

| Acción | Riesgo si se retrasa | Responsable |
|---|---|---|
| Meta Business Verification | Bloquea todo el Sprint 3 (puede tardar 2+ semanas) | Founder / CEO |
| WhatsApp Template Approval | 24–72h normales, pero puede demorar | Dev + Marketing |
| Google OAuth App Review | 1–4 semanas para scopes de Calendar | Dev |
| Comprar dominio y configurar DNS (DKIM/DMARC/SPF) | Bloquea entregabilidad de email | Dev |
| Cuenta de Railway + Supabase + Upstash | Sin costo inicial | Dev |

---

## Convenciones del código

- Todos los errores de API en español: `"La tarea solicitada no existe o no tienes acceso."`
- Fechas: siempre almacenar en UTC, convertir a timezone del usuario al mostrar (librería `luxon`)
- Phones: formato E.164 obligatorio (`+521XXXXXXXXXX`)
- Tokens de integración: cifrados a nivel de aplicación antes de guardar en DB
- Idempotency keys en todas las notificaciones: `{userId}-{taskId}-{type}-{windowTimestamp}`
- Prefijo `/v1/` en todas las rutas desde el inicio
- Logs estructurados en JSON con correlation IDs en cada request

---

## Estructura de carpetas del backend

```
tempo-api/
├── src/
│   ├── config/
│   │   ├── database.ts         # Supabase client, RLS context por request
│   │   └── redis.ts            # Upstash Redis client
│   ├── modules/
│   │   ├── auth/               # JWT, OAuth, sesiones
│   │   ├── teams/              # CRUD de equipos y cohortes
│   │   ├── tasks/              # Motor de tareas y deadlines
│   │   ├── notifications/
│   │   │   ├── orchestrator.ts # Scheduling, deduplicación, selección de canal
│   │   │   ├── providers/
│   │   │   │   ├── whatsapp.ts # Meta Cloud API client
│   │   │   │   └── email.ts    # Resend client
│   │   │   └── templates/      # React Email templates
│   │   ├── integrations/       # Slack, Notion, Google Calendar
│   │   └── billing/            # Stripe subscriptions
│   ├── plugins/
│   │   ├── auth.ts             # Fastify plugin: JWT verify + roles
│   │   └── rateLimit.ts        # Rate limiting por ruta
│   ├── workers/
│   │   └── notification.worker.ts  # BullMQ worker process
│   ├── jobs/
│   │   └── scheduler.ts        # Cron jobs: digests, reminders, syncs
│   ├── webhooks/               # Receivers: WhatsApp, Stripe, Notion, Google
│   └── db/
│       └── schema.sql          # Fuente de verdad del schema PostgreSQL
├── emails/                     # React Email components (preview local)
├── railway.json
├── package.json
└── tsconfig.json
```

---

## API endpoints definitivos

```
POST   /v1/auth/register
POST   /v1/auth/login
POST   /v1/auth/logout
POST   /v1/auth/refresh
GET    /v1/auth/me

POST   /v1/teams
GET    /v1/teams/:id
PATCH  /v1/teams/:id
POST   /v1/teams/:id/members
PATCH  /v1/teams/:id/members/:userId/role
DELETE /v1/teams/:id/members/:userId

GET    /v1/cohorts/:id/overview
GET    /v1/cohorts/:id/milestones

POST   /v1/tasks
GET    /v1/tasks/:id
PATCH  /v1/tasks/:id
DELETE /v1/tasks/:id
POST   /v1/tasks/:id/submit
POST   /v1/tasks/:id/approve
POST   /v1/tasks/:id/reject
GET    /v1/tasks?teamId=&status=&dueAfter=&dueBefore=&assigneeId=

GET    /v1/users/:id/notifications/preferences
PATCH  /v1/users/:id/notifications/preferences

POST   /v1/integrations/:provider/connect
DELETE /v1/integrations/:provider
POST   /v1/integrations/:provider/sync

POST   /v1/webhooks/whatsapp
POST   /v1/webhooks/google
POST   /v1/webhooks/notion
POST   /v1/webhooks/slack
POST   /v1/webhooks/stripe
```

---

## Planes y pricing

| Plan | Precio | Límites | Canales |
|---|---|---|---|
| Cohorte | Gratis | 10 miembros, 50 deadlines | Email only |
| Operadores | $12/usuario/mes (anual) | Ilimitado | WhatsApp + Email + Slack + Integraciones |
| Empresas 30X | Custom | Ilimitado | Todo + SSO/SAML + SLA + API |
