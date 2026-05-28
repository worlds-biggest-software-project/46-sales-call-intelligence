# Sales Call Intelligence — Development Plan

> Project: 046-sales-call-intelligence
> Created: 2026-05-25
> Status: Planning

---

## Technology Decisions

### Decision 1: Data Model — Hybrid Relational + JSONB (Suggestion 3)

**Choice:** Data Model Suggestion 3 (Hybrid Relational + JSONB)

**Rationale:**
- **MVP velocity** is the top priority for a mid-market challenger entering a $32B market dominated by Gong and Chorus. The hybrid model's 16 tables (vs. 33 normalized or event-sourced complexity) accelerates initial development.
- **Methodology framework flexibility** is a key differentiator. The single `methodology_scores` table with JSONB payloads supports MEDDIC, BANT, SPICED, and customer-defined frameworks without DDL changes — essential for mid-market customers who each have their own scoring preferences.
- **AI analysis outputs evolve rapidly.** As LLM capabilities improve, new analysis types (competitive positioning, coaching suggestions, win/loss patterns) can be added as JSONB fields without schema migrations.
- **Utterance-level JSONB arrays** match the format returned by ASR providers (AssemblyAI, Whisper API), reducing the data transformation layer. Full-text search uses a dedicated `full_text` column with GIN indexing.
- **Audit log** provides sufficient compliance trail for SOC 2 and GDPR without the operational complexity of a full event-sourced system. If the product matures to enterprise scale requiring temporal queries, the audit log can be migrated to an event store in a future phase.

**Rejected alternatives:**
- Suggestion 1 (Normalized Relational): Too many tables (33) and too rigid for rapid AI feature iteration. Adding new methodology frameworks requires DDL changes.
- Suggestion 2 (Event-Sourced CQRS): Excellent for audit trails and temporal queries but introduces significant architectural complexity (projection engines, eventual consistency, dead letter queues) that is disproportionate to MVP requirements.

---

### Decision 2: Backend Runtime — Node.js / TypeScript

**Rationale:**
- TypeScript provides type safety for JSONB payload validation at the application layer (critical since the hybrid model relies on app-level validation rather than SQL constraints).
- Mature ecosystem for the integration-heavy workload: OAuth libraries, CRM SDKs (simple-salesforce alternative `jsforce`, HubSpot official Node SDK), WebSocket support for future real-time features.
- Shared language with the frontend reduces context switching for a small team.
- Strong async I/O model suits the pipeline nature of the product (concurrent ASR calls, CRM syncs, LLM analysis).

---

### Decision 3: Frontend — Next.js (React)

**Rationale:**
- Server-side rendering for dashboard pages (SEO not critical, but SSR reduces time-to-interactive for data-heavy coaching dashboards).
- App Router with Server Components for efficient data loading patterns.
- Extensive component library ecosystem (shadcn/ui for rapid UI development).
- Industry-standard for B2B SaaS products in this category.

---

### Decision 4: Database — PostgreSQL 16+

**Rationale:**
- Native JSONB with GIN indexing is the foundation of the hybrid data model.
- Row-Level Security for multi-tenant isolation.
- Full-text search via `tsvector` and GIN indexes eliminates the need for a separate Elasticsearch deployment at MVP scale.
- Mature, well-understood, excellent tooling (pgAdmin, pg_dump, logical replication).

---

### Decision 5: Speech-to-Text — AssemblyAI (primary) with Whisper fallback

**Rationale:**
- AssemblyAI provides transcription, speaker diarization, sentiment analysis, and entity detection in a single API — reducing pipeline complexity vs. assembling Whisper + pyannote.audio + custom NLP.
- Higher accuracy than self-hosted Whisper for production sales calls (especially accented English and domain-specific vocabulary).
- Whisper (self-hosted) serves as a fallback for cost optimization on high-volume accounts and as the foundation for a future self-hosted deployment option.
- Documented Whisper hallucination risk (Koenecke et al., 2024) makes a commercial ASR provider the safer default for production coaching use cases.

---

### Decision 6: Meeting Bot Infrastructure — Recall.ai

**Rationale:**
- Recall.ai abstracts meeting bot lifecycle across Zoom, Google Meet, Teams, and Webex behind a single REST API.
- Building and maintaining platform-specific meeting bots is a multi-month engineering effort with constant API change risk. Recall.ai eliminates this.
- Real-time and post-meeting transcription support via webhook events.
- Enables the team to focus on the AI analysis and coaching differentiation rather than call-capture plumbing.

---

### Decision 7: LLM Provider — Anthropic Claude (primary)

**Rationale:**
- Strong structured output capabilities for methodology scoring (JSON mode with schema validation).
- Large context windows accommodate full call transcripts (30-60 minute calls produce 5,000-15,000 words).
- Prompt caching reduces cost and latency for repeated analysis patterns (e.g., the same MEDDIC scoring prompt applied to every call).
- Versioned prompts with model pinning enable reproducible analysis across model updates.

---

### Decision 8: Object Storage — AWS S3 (or compatible)

**Rationale:**
- Industry-standard for audio/video recording storage with lifecycle policies for GDPR/CCPA retention management.
- Pre-signed URLs for secure, time-limited playback without proxying audio through the application server.
- S3-compatible APIs (Cloudflare R2, MinIO) provide vendor flexibility and self-hosted deployment options.

---

### Decision 9: Background Job Processing — BullMQ (Redis-backed)

**Rationale:**
- The call processing pipeline (recording received -> transcription -> diarization -> AI analysis -> CRM sync -> notifications) is inherently asynchronous and multi-step.
- BullMQ provides job queues, retries, rate limiting, and progress tracking — all needed for a pipeline where external API calls (ASR, LLM, CRM) can fail.
- Redis also serves as the caching layer for session management and frequently accessed dashboard data.

---

### Decision 10: Authentication — NextAuth.js with OpenID Connect

**Rationale:**
- Enterprise buyers require SSO via Google Workspace and Microsoft Entra ID (formerly Azure AD). OpenID Connect is the standard.
- NextAuth.js provides a battle-tested OAuth/OIDC implementation for Next.js with support for multiple providers.
- Aligns with RFC 6749 (OAuth 2.0) and OpenID Connect Core 1.0 as identified in the standards research.

---

## Project Structure

```
sales-call-intelligence/
├── apps/
│   └── web/                          # Next.js application
│       ├── src/
│       │   ├── app/                  # App Router pages
│       │   │   ├── (auth)/           # Login, SSO callbacks
│       │   │   ├── (dashboard)/      # Protected dashboard routes
│       │   │   │   ├── calls/        # Call list, call detail, transcript viewer
│       │   │   │   ├── deals/        # Deal pipeline, deal detail
│       │   │   │   ├── coaching/     # Coaching dashboard, scorecards
│       │   │   │   ├── analytics/    # Team analytics, trackers
│       │   │   │   └── settings/     # Org settings, integrations, users
│       │   │   └── api/              # API routes
│       │   ├── components/           # React components
│       │   │   ├── calls/            # Call card, transcript viewer, audio player
│       │   │   ├── deals/            # Deal board, risk signals, health score
│       │   │   ├── coaching/         # Scorecard, coaching moments
│       │   │   ├── methodology/      # MEDDIC/BANT/SPICED score displays
│       │   │   └── shared/           # Layout, navigation, data tables
│       │   ├── lib/                  # Shared utilities
│       │   │   ├── db/               # Database client, queries, migrations
│       │   │   ├── auth/             # NextAuth config, session helpers
│       │   │   └── validators/       # Zod schemas for JSONB payloads
│       │   └── hooks/                # React hooks
│       └── public/                   # Static assets
├── packages/
│   ├── pipeline/                     # Call processing pipeline
│   │   ├── src/
│   │   │   ├── jobs/                 # BullMQ job handlers
│   │   │   │   ├── transcribe.ts     # ASR transcription job
│   │   │   │   ├── diarize.ts        # Speaker diarization job
│   │   │   │   ├── analyze.ts        # LLM analysis job (summary, analytics)
│   │   │   │   ├── score.ts          # Methodology scoring job
│   │   │   │   ├── risk-detect.ts    # Deal risk signal detection job
│   │   │   │   ├── crm-sync.ts       # CRM write-back job
│   │   │   │   └── notify.ts         # Notification dispatch job
│   │   │   ├── providers/            # External service adapters
│   │   │   │   ├── assemblyai.ts     # AssemblyAI client
│   │   │   │   ├── whisper.ts        # Whisper fallback client
│   │   │   │   ├── recall.ts         # Recall.ai meeting bot client
│   │   │   │   ├── claude.ts         # Anthropic Claude client
│   │   │   │   ├── salesforce.ts     # Salesforce REST API client
│   │   │   │   └── hubspot.ts        # HubSpot API client
│   │   │   └── prompts/              # Versioned LLM prompt templates
│   │   │       ├── summary-v1.ts
│   │   │       ├── meddic-v1.ts
│   │   │       ├── bant-v1.ts
│   │   │       ├── spiced-v1.ts
│   │   │       └── risk-signals-v1.ts
│   │   └── tests/
│   ├── db/                           # Database package
│   │   ├── migrations/               # SQL migration files
│   │   ├── seeds/                    # Seed data for development
│   │   └── src/
│   │       ├── schema.ts             # Drizzle ORM schema definitions
│   │       ├── client.ts             # Database connection + RLS setup
│   │       └── queries/              # Typed query builders
│   └── shared/                       # Shared types and utilities
│       └── src/
│           ├── types/                # TypeScript type definitions
│           │   ├── call.ts
│           │   ├── deal.ts
│           │   ├── methodology.ts
│           │   └── coaching.ts
│           ├── validators/           # Zod schemas for JSONB validation
│           └── constants/            # Enums, methodology field definitions
├── infrastructure/
│   ├── docker-compose.yml            # Local dev environment
│   └── terraform/                    # Cloud infrastructure (future)
├── turbo.json                        # Turborepo config
├── package.json                      # Root workspace config
└── tsconfig.json                     # Root TypeScript config
```

---

## Phase Dependency Graph

```
Phase 1: Foundation
    │
    ├──> Phase 2: Call Capture & Transcription
    │        │
    │        ├──> Phase 3: AI Analysis Pipeline
    │        │        │
    │        │        ├──> Phase 5: Methodology Scoring & Deal Intelligence
    │        │        │        │
    │        │        │        └──> Phase 7: Coaching Engine
    │        │        │                 │
    │        │        │                 └──> Phase 9: Win/Loss Analytics
    │        │        │
    │        │        └──> Phase 6: Keyword Trackers & Entity Detection
    │        │
    │        └──> Phase 4: CRM Integration
    │                 │
    │                 └──> Phase 5 (also depends on Phase 4)
    │
    └──> Phase 8: Notifications & Collaboration
             │
             └──> Phase 10: Admin, Compliance & Hardening
                      │
                      └──> Phase 11: Real-Time Coaching (Backlog)
                               │
                               └──> Phase 12: Self-Hosted & Multilingual (Backlog)
```

**Critical path:** Phase 1 -> Phase 2 -> Phase 3 -> Phase 5 -> Phase 7

---

## Phase Definitions

---

### Phase 1: Foundation

**Goal:** Establish the project scaffolding, database schema, authentication, and local development environment. At the end of this phase, a developer can log in, see an empty dashboard, and the database is ready to receive data.

**Duration estimate:** 2-3 weeks

#### Task 1.1: Project Scaffolding & Monorepo Setup

**What:** Initialize the Turborepo monorepo with the `apps/web` (Next.js), `packages/pipeline`, `packages/db`, and `packages/shared` workspaces. Configure TypeScript, ESLint, Prettier, and shared tsconfig.

**Design:**

```typescript
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "pipeline": {
    "build": { "dependsOn": ["^build"], "outputs": [".next/**", "dist/**"] },
    "dev": { "cache": false, "persistent": true },
    "test": { "dependsOn": ["build"] },
    "lint": {},
    "db:migrate": { "cache": false }
  }
}

// package.json (root)
{
  "name": "sales-call-intelligence",
  "private": true,
  "workspaces": ["apps/*", "packages/*"],
  "scripts": {
    "dev": "turbo dev",
    "build": "turbo build",
    "test": "turbo test",
    "lint": "turbo lint",
    "db:migrate": "turbo db:migrate --filter=@sci/db"
  }
}
```

**Testing:**
- `npm run build` completes without errors across all workspaces.
- `npm run lint` passes on scaffolded code.
- `npm run dev` starts the Next.js dev server and pipeline worker process.
- TypeScript path aliases resolve correctly between packages (e.g., `@sci/shared/types` imports work from `apps/web`).

---

#### Task 1.2: Database Schema & Migrations

**What:** Implement the Hybrid Relational + JSONB schema (Data Model Suggestion 3) using Drizzle ORM with PostgreSQL migration files. Create all 16 tables, indexes, and RLS policies.

**Design:**

```typescript
// packages/db/src/schema.ts (excerpt — calls table)
import { pgTable, uuid, varchar, integer, timestamptz, jsonb, index } from 'drizzle-orm/pg-core';

export const calls = pgTable('calls', {
  id: uuid('id').primaryKey().defaultRandom(),
  orgId: uuid('org_id').notNull().references(() => organizations.id, { onDelete: 'cascade' }),
  title: varchar('title', { length: 500 }),
  direction: varchar('direction', { length: 10 }).notNull().default('unknown'),
  callType: varchar('call_type', { length: 30 }).notNull().default('external'),
  platform: varchar('platform', { length: 30 }),
  platformMeetingId: varchar('platform_meeting_id', { length: 255 }),
  actualStart: timestamptz('actual_start').notNull(),
  actualEnd: timestamptz('actual_end'),
  durationSeconds: integer('duration_seconds'),
  languageCode: varchar('language_code', { length: 10 }).default('en'),
  status: varchar('status', { length: 20 }).notNull().default('scheduled'),
  createdBy: uuid('created_by').references(() => users.id, { onDelete: 'set null' }),
  participants: jsonb('participants').notNull().default([]),
  consentStatus: jsonb('consent_status').notNull().default([]),
  recording: jsonb('recording'),
  createdAt: timestamptz('created_at').notNull().defaultNow(),
  updatedAt: timestamptz('updated_at').notNull().defaultNow(),
}, (table) => ({
  orgIdx: index('idx_calls_org').on(table.orgId),
  startIdx: index('idx_calls_start').on(table.actualStart),
  statusIdx: index('idx_calls_status').on(table.status),
}));
```

```typescript
// packages/db/src/validators/call.ts (Zod schema for JSONB validation)
import { z } from 'zod';

export const ParticipantSchema = z.object({
  id: z.string().uuid(),
  type: z.enum(['internal', 'external']),
  userId: z.string().uuid().optional(),
  name: z.string().min(1),
  email: z.string().email().optional(),
  company: z.string().optional(),
  title: z.string().optional(),
  role: z.enum(['host', 'presenter', 'attendee']).optional(),
  speakerLabel: z.string().optional(),
  talkTimeSeconds: z.number().int().min(0).optional(),
  talkRatio: z.number().min(0).max(1).optional(),
  joinedAt: z.string().datetime().optional(),
  leftAt: z.string().datetime().optional(),
});

export const ConsentRecordSchema = z.object({
  participantId: z.string().uuid(),
  jurisdiction: z.string().min(2).max(10),
  consentModel: z.enum(['one_party', 'two_party', 'all_party', 'opt_in']),
  consentGiven: z.boolean(),
  method: z.enum(['verbal_announcement', 'button_click', 'email_prior', 'implied']),
  timestamp: z.string().datetime(),
});
```

**Testing:**
- `npm run db:migrate` applies all migrations to a clean PostgreSQL 16 instance without errors.
- `npm run db:migrate` is idempotent (running twice produces no changes).
- All 16 tables are created with correct column types, constraints, and indexes (verify with `\d+ <table>` in psql).
- RLS policies are active: queries without `app.current_org_id` set return zero rows.
- Zod validators correctly reject malformed JSONB payloads (test with at least 3 invalid inputs per schema: missing required fields, wrong types, values outside allowed enums).
- Seed script populates a demo organization with 2 users, 1 team, and confirms data is queryable.

---

#### Task 1.3: Authentication & Multi-Tenancy

**What:** Implement NextAuth.js with Google and Microsoft Entra ID (Azure AD) OpenID Connect providers. Create the signup/login flow, session management, and org-scoped middleware that sets `app.current_org_id` for RLS.

**Design:**

```typescript
// apps/web/src/lib/auth/config.ts
import NextAuth from 'next-auth';
import Google from 'next-auth/providers/google';
import MicrosoftEntraId from 'next-auth/providers/microsoft-entra-id';
import { DrizzleAdapter } from '@auth/drizzle-adapter';
import { db } from '@sci/db';

export const { handlers, signIn, signOut, auth } = NextAuth({
  adapter: DrizzleAdapter(db),
  providers: [
    Google({ clientId: process.env.GOOGLE_CLIENT_ID!, clientSecret: process.env.GOOGLE_CLIENT_SECRET! }),
    MicrosoftEntraId({ clientId: process.env.AZURE_CLIENT_ID!, clientSecret: process.env.AZURE_CLIENT_SECRET!, tenantId: process.env.AZURE_TENANT_ID! }),
  ],
  callbacks: {
    async session({ session, user }) {
      // Attach org_id and role to session for RLS and authorization
      const dbUser = await db.query.users.findFirst({ where: eq(users.email, user.email) });
      session.user.orgId = dbUser?.orgId;
      session.user.role = dbUser?.role;
      return session;
    },
  },
});

// apps/web/src/middleware.ts — set RLS context on every request
import { auth } from '@/lib/auth/config';
import { db } from '@sci/db';

export default auth(async (req) => {
  if (req.auth?.user?.orgId) {
    await db.execute(sql`SET LOCAL app.current_org_id = ${req.auth.user.orgId}`);
  }
});
```

**Testing:**
- Google OAuth login flow: user is redirected to Google consent screen, returns to dashboard, session is created.
- Microsoft Entra ID login flow: same flow with Microsoft login.
- Session contains `orgId` and `role` after login.
- Unauthenticated requests to `/dashboard/*` redirect to `/login`.
- RLS enforcement: a user from Org A cannot see data from Org B (create 2 test orgs, insert data in each, verify cross-org queries return empty).
- Session expiry: after session timeout, user is redirected to login.
- Role-based access: `viewer` role cannot access `/settings/users` page; `admin` role can.

---

#### Task 1.4: Local Development Environment

**What:** Create a Docker Compose file for local development with PostgreSQL 16, Redis (for BullMQ), and MinIO (S3-compatible object storage). Include seed data and environment variable templates.

**Design:**

```yaml
# infrastructure/docker-compose.yml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: sci_dev
      POSTGRES_USER: sci
      POSTGRES_PASSWORD: dev_password
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes:
      - minio_data:/data

volumes:
  pgdata:
  minio_data:
```

**Testing:**
- `docker compose up -d` starts all three services without errors.
- PostgreSQL is accessible on port 5432 and accepts connections with the configured credentials.
- Redis is accessible on port 6379 and responds to `PING`.
- MinIO console is accessible at `http://localhost:9001` and a test file upload/download succeeds.
- `npm run dev` connects to all three services and the Next.js app loads at `http://localhost:3000`.

---

#### Task 1.5: Empty Dashboard Shell

**What:** Build the authenticated dashboard layout with sidebar navigation, top bar with user menu, and placeholder pages for Calls, Deals, Coaching, Analytics, and Settings. Use shadcn/ui components.

**Design:**

```typescript
// apps/web/src/app/(dashboard)/layout.tsx
import { auth } from '@/lib/auth/config';
import { redirect } from 'next/navigation';
import { Sidebar } from '@/components/shared/sidebar';
import { TopBar } from '@/components/shared/top-bar';

export default async function DashboardLayout({ children }: { children: React.ReactNode }) {
  const session = await auth();
  if (!session) redirect('/login');

  return (
    <div className="flex h-screen">
      <Sidebar activeOrg={session.user.orgId} role={session.user.role} />
      <div className="flex-1 flex flex-col">
        <TopBar user={session.user} />
        <main className="flex-1 overflow-auto p-6 bg-muted/30">
          {children}
        </main>
      </div>
    </div>
  );
}
```

Sidebar navigation items: Calls, Deals, Coaching, Analytics, Settings (with sub-items: Integrations, Team, Profile).

**Testing:**
- Dashboard loads with sidebar, top bar, and main content area.
- Navigation links route to correct placeholder pages without full-page reloads.
- User menu shows user name and email, with "Sign out" option that clears the session.
- Sidebar highlights the active page.
- Responsive: on mobile widths (<768px), sidebar collapses to a hamburger menu.
- All placeholder pages show the page title and an "Under construction" state.

---

**Phase 1 Definition of Done:**
- [ ] Monorepo builds and lints without errors
- [ ] All 16 database tables are created via migrations
- [ ] RLS policies enforce multi-tenant isolation
- [ ] Google and Microsoft SSO login flows work end-to-end
- [ ] Docker Compose provides a one-command local dev environment
- [ ] Dashboard shell renders with navigation between all placeholder pages
- [ ] At least one integration test verifies RLS isolation (Org A cannot see Org B data)

---

### Phase 2: Call Capture & Transcription

**Goal:** Enable automatic recording and transcription of sales calls from Zoom, Teams, and Google Meet. At the end of this phase, a user can connect their calendar, have a bot join their scheduled meetings, and view transcripts with speaker attribution in the dashboard.

**Duration estimate:** 3-4 weeks

**Dependencies:** Phase 1

#### Task 2.1: Recall.ai Meeting Bot Integration

**What:** Integrate with Recall.ai to deploy recording bots to meetings. Implement the bot lifecycle: schedule bot join from calendar events, handle real-time webhook events (bot joined, recording started, recording ended), and store raw audio in S3/MinIO.

**Design:**

```typescript
// packages/pipeline/src/providers/recall.ts
import { RecallClient } from './recall-client';

export class RecallProvider {
  private client: RecallClient;

  constructor(apiKey: string) {
    this.client = new RecallClient(apiKey);
  }

  async deployBot(meetingUrl: string, options: {
    botName: string;
    joinAt?: Date;
    consentMessage?: string;
  }): Promise<{ botId: string }> {
    const response = await this.client.post('/api/v1/bot', {
      meeting_url: meetingUrl,
      bot_name: options.botName,
      join_at: options.joinAt?.toISOString(),
      chat_on_join: options.consentMessage ? {
        message: options.consentMessage,
        send_to: 'everyone',
      } : undefined,
      real_time_transcription: {
        destination_url: `${process.env.WEBHOOK_BASE_URL}/api/webhooks/recall/transcript`,
      },
    });
    return { botId: response.id };
  }

  async getRecording(botId: string): Promise<{ url: string; format: string }> {
    const bot = await this.client.get(`/api/v1/bot/${botId}`);
    return { url: bot.video_url, format: 'mp4' };
  }
}
```

```typescript
// apps/web/src/app/api/webhooks/recall/route.ts
export async function POST(request: Request) {
  const event = await request.json();

  switch (event.event) {
    case 'bot.join_call':
      await callQueue.add('bot-joined', { botId: event.data.bot_id, callId: event.data.metadata.call_id });
      break;
    case 'bot.recording_done':
      await callQueue.add('recording-complete', {
        botId: event.data.bot_id,
        callId: event.data.metadata.call_id,
        videoUrl: event.data.video_url,
      });
      break;
    case 'bot.transcription':
      await callQueue.add('realtime-utterance', {
        callId: event.data.metadata.call_id,
        speaker: event.data.speaker,
        text: event.data.text,
        startMs: event.data.start_time_ms,
        endMs: event.data.end_time_ms,
      });
      break;
  }
  return Response.json({ ok: true });
}
```

**Testing:**
- Bot deploys to a test Zoom meeting URL via Recall.ai API (mock in test, real in staging).
- Webhook handler receives and parses `bot.join_call`, `bot.recording_done`, and `bot.transcription` events correctly.
- Invalid webhook payloads return 400 and are logged without crashing.
- Recording file is downloaded from Recall.ai and uploaded to S3/MinIO.
- The `calls` table row is updated with recording metadata (storage path, format, file size, duration).
- Bot deployment failure (invalid meeting URL) is handled gracefully with error logging and user notification.

---

#### Task 2.2: Calendar Integration & Auto-Scheduling

**What:** Connect to Google Calendar and Microsoft Outlook Calendar via OAuth to detect scheduled meetings. Automatically deploy a recording bot to meetings that match scheduling rules (e.g., external meetings, meetings with CRM contacts).

**Design:**

```typescript
// packages/pipeline/src/jobs/calendar-sync.ts
export async function calendarSyncJob(orgId: string) {
  const integrations = await db.query.integrations.findMany({
    where: and(eq(integrations.orgId, orgId), inArray(integrations.provider, ['google_calendar', 'outlook_calendar'])),
  });

  for (const integration of integrations) {
    const events = await fetchUpcomingEvents(integration, { hoursAhead: 2 });

    for (const event of events) {
      if (!shouldRecordMeeting(event, integration.config)) continue;
      if (await botAlreadyScheduled(event.meetingUrl)) continue;

      const call = await createCallRecord(orgId, event);
      const consentMessage = await buildConsentMessage(event.attendees);

      await recallProvider.deployBot(event.meetingUrl, {
        botName: `${integration.config.botName || 'Call Intelligence'} Notetaker`,
        joinAt: new Date(event.startTime),
        consentMessage,
      });
    }
  }
}

function shouldRecordMeeting(event: CalendarEvent, config: IntegrationConfig): boolean {
  // Skip internal-only meetings unless configured to record them
  if (event.isInternalOnly && !config.recordInternalMeetings) return false;
  // Skip if declined or cancelled
  if (event.status === 'declined' || event.status === 'cancelled') return false;
  // Must have a supported meeting URL (Zoom, Teams, Google Meet)
  return !!extractMeetingUrl(event);
}
```

**Testing:**
- Google Calendar OAuth flow: user authorizes, token is stored, upcoming meetings are fetched.
- Outlook Calendar OAuth flow: same test.
- Calendar sync job runs every 15 minutes and detects new meetings scheduled within the next 2 hours.
- Meetings without a video conferencing URL are skipped.
- Internal-only meetings are skipped by default (can be enabled via org settings).
- Duplicate bot deployment is prevented (same meeting URL does not get two bots).
- Calendar disconnect: revoking the integration stops bot scheduling.
- Cancelled meetings do not get bots deployed.

---

#### Task 2.3: Transcription Pipeline (AssemblyAI + Whisper)

**What:** Build the transcription pipeline that takes a recording (audio/video file from S3), sends it to AssemblyAI for transcription with speaker diarization, normalizes the output into the canonical JSONB utterances format, and stores the result in the `transcripts` table. Include Whisper as a fallback provider.

**Design:**

```typescript
// packages/pipeline/src/jobs/transcribe.ts
import { AssemblyAI } from 'assemblyai';

export async function transcribeJob(data: { callId: string; recordingPath: string }) {
  const call = await db.query.calls.findFirst({ where: eq(calls.id, data.callId) });
  if (!call) throw new Error(`Call ${data.callId} not found`);

  // Create transcript record in processing state
  const [transcript] = await db.insert(transcripts).values({
    callId: data.callId,
    orgId: call.orgId,
    asrProvider: 'assemblyai',
    status: 'processing',
  }).returning();

  const startTime = Date.now();

  try {
    const aai = new AssemblyAI({ apiKey: process.env.ASSEMBLYAI_API_KEY! });
    const result = await aai.transcripts.transcribe({
      audio_url: getPresignedUrl(data.recordingPath),
      speaker_labels: true,
      sentiment_analysis: true,
      entity_detection: true,
      language_code: call.languageCode || 'en',
    });

    // Normalize AssemblyAI utterances to canonical format
    const utterances = result.utterances!.map((u, idx) => ({
      seq: idx + 1,
      speaker_label: u.speaker,
      start_ms: u.start,
      end_ms: u.end,
      text: u.text,
      confidence: u.confidence,
      sentiment: result.sentiment_analysis_results?.find(s => s.start === u.start)?.sentiment,
      sentiment_score: result.sentiment_analysis_results?.find(s => s.start === u.start)?.confidence,
      words: u.words?.map(w => ({ word: w.text, start: w.start, end: w.end, confidence: w.confidence })),
    }));

    const fullText = utterances.map(u => u.text).join(' ');

    await db.update(transcripts).set({
      asrModel: 'assemblyai-best',
      languageCode: result.language_code || 'en',
      confidenceAvg: result.confidence,
      wordCount: result.words?.length || 0,
      status: 'completed',
      processingTimeMs: Date.now() - startTime,
      utterances: utterances,
      fullText: fullText,
      updatedAt: new Date(),
    }).where(eq(transcripts.id, transcript.id));

    // Trigger downstream jobs
    await analysisQueue.add('analyze-call', { callId: data.callId, transcriptId: transcript.id });

  } catch (error) {
    // Fallback to Whisper if AssemblyAI fails
    await whisperFallbackQueue.add('transcribe-whisper', { callId: data.callId, recordingPath: data.recordingPath });

    await db.update(transcripts).set({
      status: 'failed',
      updatedAt: new Date(),
    }).where(eq(transcripts.id, transcript.id));
  }
}
```

**Testing:**
- A 5-minute test recording is transcribed via AssemblyAI with speaker diarization producing at least 2 distinct speaker labels.
- Utterances JSONB array contains all required fields: `seq`, `speaker_label`, `start_ms`, `end_ms`, `text`, `confidence`.
- `full_text` column is populated and full-text search query (`to_tsvector @@ plainto_tsquery`) returns the correct transcript.
- Confidence score is present and within 0.0-1.0 range.
- Processing time is recorded in `processing_time_ms`.
- AssemblyAI failure triggers Whisper fallback (mock AssemblyAI to return 500, verify Whisper job is enqueued).
- Whisper fallback produces the same canonical utterance format.
- Duplicate transcription of the same call is prevented (UNIQUE constraint on `transcripts.call_id`).
- Transcript status transitions: `processing` -> `completed` or `processing` -> `failed`.

---

#### Task 2.4: Call List & Transcript Viewer UI

**What:** Build the Calls list page (table with sortable columns: date, title, duration, participants, status) and the Call Detail page (audio player with synchronized transcript, speaker labels, and basic talk-time statistics).

**Design:**

```typescript
// apps/web/src/app/(dashboard)/calls/[id]/page.tsx
import { TranscriptViewer } from '@/components/calls/transcript-viewer';
import { AudioPlayer } from '@/components/calls/audio-player';
import { CallHeader } from '@/components/calls/call-header';
import { TalkTimeChart } from '@/components/calls/talk-time-chart';

export default async function CallDetailPage({ params }: { params: { id: string } }) {
  const call = await getCallWithTranscript(params.id);
  if (!call) notFound();

  return (
    <div className="grid grid-cols-3 gap-6">
      <div className="col-span-2 space-y-4">
        <CallHeader call={call} />
        <AudioPlayer
          src={call.recording?.presignedUrl}
          duration={call.durationSeconds}
        />
        <TranscriptViewer
          utterances={call.transcript?.utterances || []}
          participants={call.participants}
        />
      </div>
      <div className="space-y-4">
        <TalkTimeChart participants={call.participants} />
        {/* Placeholder for AI summary, methodology scores (Phase 3+) */}
      </div>
    </div>
  );
}

// apps/web/src/components/calls/transcript-viewer.tsx
export function TranscriptViewer({ utterances, participants }: TranscriptViewerProps) {
  // Each utterance renders as a chat-style bubble with:
  // - Speaker avatar/name (resolved from participants by speaker_label)
  // - Timestamp (clickable to seek audio player)
  // - Transcript text
  // - Confidence indicator (low confidence segments highlighted in yellow)
  return (
    <div className="space-y-3">
      {utterances.map((u) => (
        <UtteranceBubble
          key={u.seq}
          utterance={u}
          speaker={resolveSpeaker(u.speaker_label, participants)}
        />
      ))}
    </div>
  );
}
```

**Testing:**
- Calls list page displays all calls for the current organization, sorted by date descending.
- Sorting works on date, duration, and title columns.
- Filtering by status (completed, processing, failed) works.
- Call detail page loads the audio player and transcript viewer.
- Audio player plays the recording with seek controls (play, pause, skip forward/back 10s).
- Clicking a transcript utterance timestamp seeks the audio player to that position.
- Speaker labels are resolved to participant names with distinct colors per speaker.
- Low confidence utterances (< 0.7) are visually highlighted.
- Talk-time chart shows a bar or pie chart of per-speaker talk time.
- Empty state: call with no transcript shows "Transcription in progress" or "Transcription failed" status.
- Pagination: calls list handles > 50 calls with pagination controls.

---

#### Task 2.5: Consent Management

**What:** Implement geographic-aware recording consent. Detect participant jurisdictions from email domains and phone numbers, determine the applicable consent model (one-party, two-party), and configure the recording bot to announce the consent message. Store consent records in the call's `consent_status` JSONB.

**Design:**

```typescript
// packages/pipeline/src/consent/consent-engine.ts
import jurisdictions from './jurisdiction-data.json'; // ISO 3166-1 based

export function determineConsentRequirements(
  participants: Participant[]
): { requiresAnnouncement: boolean; consentModel: string; message: string } {
  const participantJurisdictions = participants.map(p => resolveJurisdiction(p));

  // Apply strictest consent model among all participants
  const strictest = participantJurisdictions.reduce((acc, j) => {
    const jData = jurisdictions[j];
    if (!jData) return acc;
    if (jData.consentModel === 'all_party') return 'all_party';
    if (jData.consentModel === 'two_party' && acc !== 'all_party') return 'two_party';
    return acc;
  }, 'one_party' as string);

  return {
    requiresAnnouncement: strictest !== 'one_party',
    consentModel: strictest,
    message: buildConsentMessage(strictest),
  };
}

function resolveJurisdiction(participant: Participant): string {
  // Heuristic: use email domain TLD, phone country code, or org setting default
  if (participant.email?.endsWith('.de')) return 'DE';
  if (participant.email?.endsWith('.co.uk')) return 'GB';
  // ... more rules, falling back to org default jurisdiction
  return 'US'; // default
}
```

**Testing:**
- A call with a participant whose email ends in `.de` triggers a GDPR-compliant two-party consent announcement.
- A call with all US participants in a one-party consent state (e.g., New York) does not require explicit announcement.
- A call with a participant in California triggers two-party consent (California is a two-party consent state).
- The strictest applicable consent model is always applied (if one participant requires two-party, all get two-party).
- Consent records are stored in `calls.consent_status` JSONB with jurisdiction, method, and timestamp.
- The consent message is sent to the meeting chat via Recall.ai before recording begins.
- A call where consent is denied/revoked has the recording deleted within 24 hours (verify via retention job).

---

**Phase 2 Definition of Done:**
- [ ] Recall.ai bot successfully joins and records a Zoom meeting
- [ ] Calendar integration detects and auto-schedules bots for upcoming meetings
- [ ] Recordings are stored in S3/MinIO with metadata in the database
- [ ] AssemblyAI transcription produces speaker-diarized transcripts in canonical JSONB format
- [ ] Whisper fallback works when AssemblyAI is unavailable
- [ ] Call list page displays calls with sorting, filtering, and pagination
- [ ] Call detail page shows synchronized audio player and transcript viewer
- [ ] Consent engine applies jurisdiction-appropriate consent requirements
- [ ] End-to-end: schedule a meeting -> bot joins -> records -> transcribes -> transcript visible in UI

---

### Phase 3: AI Analysis Pipeline

**Goal:** Generate AI-powered call summaries, talk-pattern analytics, and sentiment analysis. At the end of this phase, every completed call has an AI summary with key topics, action items, next steps, and talk-pattern metrics displayed on the call detail page.

**Duration estimate:** 2-3 weeks

**Dependencies:** Phase 2

#### Task 3.1: LLM Call Summary Generation

**What:** Build the AI summary job that takes a completed transcript, sends it to Claude with a versioned prompt, and stores the structured summary (text, key topics, decisions, action items, next steps) in the `call_analysis` table.

**Design:**

```typescript
// packages/pipeline/src/prompts/summary-v1.ts
export const SUMMARY_PROMPT_V1 = `You are a sales call analyst. Analyze the following sales call transcript and provide a structured summary.

<transcript>
{{transcript}}
</transcript>

Respond with a JSON object containing:
- "text": A 2-3 paragraph executive summary of the call
- "key_topics": Array of 3-7 main topics discussed
- "decisions": Array of decisions made during the call (empty if none)
- "action_items": Array of specific action items with assignee if identifiable
- "next_steps": Array of agreed next steps with timeframes if mentioned

Focus on information relevant to advancing the sales deal.`;

// packages/pipeline/src/jobs/analyze.ts
import Anthropic from '@anthropic-ai/sdk';

export async function analyzeCallJob(data: { callId: string; transcriptId: string }) {
  const transcript = await db.query.transcripts.findFirst({
    where: eq(transcripts.id, data.transcriptId),
  });

  const formattedTranscript = formatTranscriptForLLM(transcript!.utterances);

  const client = new Anthropic();
  const response = await client.messages.create({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 4096,
    messages: [{
      role: 'user',
      content: SUMMARY_PROMPT_V1.replace('{{transcript}}', formattedTranscript),
    }],
  });

  const summary = JSON.parse(response.content[0].text);

  await db.insert(callAnalysis).values({
    callId: data.callId,
    orgId: transcript!.orgId,
    llmModel: 'claude-sonnet-4-20250514',
    llmPromptVersion: 'summary-v1',
    summary: summary,
    analyzedAt: new Date(),
  }).onConflictDoUpdate({
    target: callAnalysis.callId,
    set: { summary, llmModel: 'claude-sonnet-4-20250514', llmPromptVersion: 'summary-v1', analyzedAt: new Date(), updatedAt: new Date() },
  });
}

function formatTranscriptForLLM(utterances: Utterance[]): string {
  return utterances.map(u =>
    `[${formatTimestamp(u.start_ms)}] ${u.speaker_name || u.speaker_label}: ${u.text}`
  ).join('\n');
}
```

**Testing:**
- A test transcript of a 30-minute sales call produces a summary with all 5 required fields (text, key_topics, decisions, action_items, next_steps).
- Summary text is 100-400 words (not a single sentence, not a full transcript repetition).
- Key topics array contains 3-7 items.
- Action items include assignee names when identifiable from the transcript.
- LLM response that fails JSON parsing triggers a retry with a corrective prompt.
- Rate limit handling: if Claude returns 429, the job retries with exponential backoff.
- Prompt version is stored in `call_analysis.llm_prompt_version` for traceability.
- Re-analysis of the same call updates the existing `call_analysis` row (upsert on `call_id`).

---

#### Task 3.2: Talk-Pattern Analytics

**What:** Compute call analytics from the transcript utterances: talk-time ratios per speaker, longest monologue, question count (internal vs. external), filler word detection, and next-step clarity scoring. Store in the `call_analysis.analytics` JSONB field.

**Design:**

```typescript
// packages/pipeline/src/jobs/analytics.ts
export function computeCallAnalytics(utterances: Utterance[], participants: Participant[]): CallAnalytics {
  const speakerStats = new Map<string, SpeakerStats>();

  for (const u of utterances) {
    const stats = speakerStats.get(u.speaker_label) || newSpeakerStats();
    stats.totalMs += u.end_ms - u.start_ms;
    stats.utteranceCount++;
    stats.wordCount += u.text.split(/\s+/).length;

    // Detect questions (ends with ?)
    if (u.text.trim().endsWith('?')) {
      stats.questionCount++;
    }

    // Detect monologues (utterances > 60 seconds)
    const durationSeconds = (u.end_ms - u.start_ms) / 1000;
    if (durationSeconds > stats.longestMonologueSeconds) {
      stats.longestMonologueSeconds = durationSeconds;
    }

    // Count filler words
    const fillerPattern = /\b(um|uh|er|ah|like|you know|basically|actually|literally|sort of|kind of)\b/gi;
    const fillerMatches = u.text.match(fillerPattern);
    stats.fillerWordCount += fillerMatches?.length || 0;

    speakerStats.set(u.speaker_label, stats);
  }

  const totalMs = [...speakerStats.values()].reduce((acc, s) => acc + s.totalMs, 0);

  return {
    longest_monologue_seconds: Math.max(...[...speakerStats.values()].map(s => s.longestMonologueSeconds)),
    question_count: {
      internal: sumQuestions(speakerStats, participants, 'internal'),
      external: sumQuestions(speakerStats, participants, 'external'),
    },
    filler_word_count: [...speakerStats.values()].reduce((acc, s) => acc + s.fillerWordCount, 0),
    talk_ratios: Object.fromEntries(
      [...speakerStats.entries()].map(([label, stats]) => [label, stats.totalMs / totalMs])
    ),
    interactivity_score: computeInteractivityScore(utterances),
    next_step_clarity_score: 0, // Set by LLM in the summary job
  };
}
```

**Testing:**
- A call where Speaker A talks for 20 minutes and Speaker B talks for 10 minutes produces talk ratios of ~0.67 and ~0.33.
- Question count correctly identifies utterances ending with `?` and attributes them to internal vs. external speakers.
- Monologue detection identifies the longest uninterrupted speaker turn.
- Filler word count matches a manual count of a test transcript (within 10% tolerance for edge cases).
- Interactivity score is higher for calls with frequent turn-taking and lower for monologue-heavy calls.
- Analytics are stored in `call_analysis.analytics` JSONB and rendered on the call detail page.
- Edge case: a call with only one speaker (internal demo recording) produces valid analytics without errors.

---

#### Task 3.3: AI Summary & Analytics Display

**What:** Add the AI summary card and talk-pattern analytics visualizations to the Call Detail page. Display key topics as tags, action items as a checklist, and talk-time as a donut chart.

**Design:**

```typescript
// apps/web/src/components/calls/ai-summary-card.tsx
export function AISummaryCard({ analysis }: { analysis: CallAnalysis }) {
  return (
    <Card>
      <CardHeader><CardTitle>AI Summary</CardTitle></CardHeader>
      <CardContent className="space-y-4">
        <p className="text-sm text-muted-foreground">{analysis.summary.text}</p>

        <div>
          <h4 className="text-sm font-medium mb-2">Key Topics</h4>
          <div className="flex flex-wrap gap-1">
            {analysis.summary.key_topics.map(topic => (
              <Badge key={topic} variant="secondary">{topic}</Badge>
            ))}
          </div>
        </div>

        <div>
          <h4 className="text-sm font-medium mb-2">Action Items</h4>
          <ul className="space-y-1">
            {analysis.summary.action_items.map((item, i) => (
              <li key={i} className="flex items-start gap-2 text-sm">
                <CheckCircle2 className="h-4 w-4 mt-0.5 text-muted-foreground" />
                {item}
              </li>
            ))}
          </ul>
        </div>

        <div>
          <h4 className="text-sm font-medium mb-2">Next Steps</h4>
          <ul className="list-disc list-inside text-sm space-y-1">
            {analysis.summary.next_steps.map((step, i) => (
              <li key={i}>{step}</li>
            ))}
          </ul>
        </div>
      </CardContent>
    </Card>
  );
}
```

**Testing:**
- AI summary card renders on the call detail page with summary text, key topics, action items, and next steps.
- Key topics render as styled badges/tags.
- Action items render as a list with check icons.
- Talk-time donut chart shows per-speaker breakdown with names and percentages.
- Question count, monologue length, and filler word count display in a stats row.
- Loading state: while analysis is processing, the card shows a skeleton/shimmer placeholder.
- Error state: if analysis failed, the card shows "Analysis unavailable" with a "Retry" button.
- The "Retry" button re-enqueues the analysis job and shows a loading state.

---

**Phase 3 Definition of Done:**
- [ ] Every completed call has an AI-generated summary within 60 seconds of transcript completion
- [ ] Summary contains structured text, key topics, decisions, action items, and next steps
- [ ] Talk-pattern analytics (talk ratios, questions, monologues, filler words) are computed and stored
- [ ] Call detail page displays the AI summary card and analytics visualizations
- [ ] LLM failures are retried with exponential backoff
- [ ] Prompt version is tracked for every analysis result

---

### Phase 4: CRM Integration

**Goal:** Enable bidirectional sync with Salesforce and HubSpot. At the end of this phase, call summaries and action items are automatically written to CRM opportunity records, and deals are imported from the CRM for association with calls.

**Duration estimate:** 2-3 weeks

**Dependencies:** Phase 2

#### Task 4.1: Salesforce OAuth & API Client

**What:** Implement Salesforce Connected App OAuth 2.0 flow (Authorization Code Grant), token refresh, and a typed API client for reading Opportunities, Contacts, and Tasks, and writing call activity records (Tasks/Notes) to Opportunity records.

**Design:**

```typescript
// packages/pipeline/src/providers/salesforce.ts
import jsforce from 'jsforce';

export class SalesforceProvider {
  private conn: jsforce.Connection;

  static async fromIntegration(integration: Integration): Promise<SalesforceProvider> {
    const conn = new jsforce.Connection({
      instanceUrl: integration.config.instance_url,
      accessToken: integration.credentials.access_token,
      refreshToken: integration.credentials.refresh_token,
      oauth2: {
        clientId: process.env.SALESFORCE_CLIENT_ID!,
        clientSecret: process.env.SALESFORCE_CLIENT_SECRET!,
      },
    });

    conn.on('refresh', async (accessToken: string) => {
      await db.update(integrations).set({
        credentials: { ...integration.credentials, access_token: accessToken },
        updatedAt: new Date(),
      }).where(eq(integrations.id, integration.id));
    });

    return new SalesforceProvider(conn);
  }

  async pushCallActivity(opportunityId: string, callData: {
    subject: string;
    description: string;
    activityDate: string;
    durationMinutes: number;
  }): Promise<string> {
    const result = await this.conn.sobject('Task').create({
      WhatId: opportunityId,
      Subject: callData.subject,
      Description: callData.description,
      ActivityDate: callData.activityDate,
      CallDurationInSeconds: callData.durationMinutes * 60,
      Status: 'Completed',
      Type: 'Call',
    });
    return result.id;
  }

  async importOpportunities(lastSyncDate?: Date): Promise<SalesforceOpportunity[]> {
    const query = `SELECT Id, Name, StageName, Amount, CloseDate, Probability,
                   Account.Name, Owner.Email
                   FROM Opportunity
                   WHERE LastModifiedDate > ${lastSyncDate?.toISOString() || '2020-01-01T00:00:00Z'}
                   ORDER BY LastModifiedDate DESC
                   LIMIT 1000`;
    const result = await this.conn.query(query);
    return result.records as SalesforceOpportunity[];
  }
}
```

**Testing:**
- Salesforce OAuth flow: user clicks "Connect Salesforce" -> redirected to Salesforce login -> token stored in `integrations.credentials`.
- Token refresh: when access token expires, the client automatically refreshes and stores the new token.
- Import opportunities: fetches 10+ test opportunities from a Salesforce sandbox with correct field mapping.
- Push call activity: creates a Task on a test Opportunity with subject, description, and duration.
- Disconnect: revoking the integration marks it as `revoked` and stops all sync jobs.
- Error handling: Salesforce API errors (401 unauthorized, 400 bad request) are logged in `crm_sync_log` with error details.
- Rate limiting: respects Salesforce API rate limits (concurrent request limit).

---

#### Task 4.2: HubSpot OAuth & API Client

**What:** Implement HubSpot OAuth 2.0 flow and API client for reading Deals, Contacts, and Companies, and writing Engagement (call) records to Deals.

**Design:**

```typescript
// packages/pipeline/src/providers/hubspot.ts
import { Client } from '@hubspot/api-client';

export class HubSpotProvider {
  private client: Client;

  static async fromIntegration(integration: Integration): Promise<HubSpotProvider> {
    const client = new Client({ accessToken: integration.credentials.access_token });
    return new HubSpotProvider(client);
  }

  async pushCallEngagement(dealId: string, callData: {
    title: string;
    body: string;
    timestamp: number;
    durationMs: number;
  }): Promise<string> {
    const response = await this.client.crm.objects.calls.basicApi.create({
      properties: {
        hs_call_title: callData.title,
        hs_call_body: callData.body,
        hs_timestamp: callData.timestamp.toString(),
        hs_call_duration: callData.durationMs.toString(),
        hs_call_status: 'COMPLETED',
      },
      associations: [{
        to: { id: dealId },
        types: [{ associationCategory: 'HUBSPOT_DEFINED', associationTypeId: 206 }], // call-to-deal
      }],
    });
    return response.id;
  }

  async importDeals(lastSyncDate?: Date): Promise<HubSpotDeal[]> {
    const response = await this.client.crm.deals.searchApi.doSearch({
      filterGroups: lastSyncDate ? [{
        filters: [{ propertyName: 'hs_lastmodifieddate', operator: 'GTE', value: lastSyncDate.getTime().toString() }],
      }] : [],
      properties: ['dealname', 'dealstage', 'amount', 'closedate', 'hubspot_owner_id'],
      limit: 100,
    });
    return response.results;
  }
}
```

**Testing:**
- HubSpot OAuth flow: user clicks "Connect HubSpot" -> redirected to HubSpot -> token stored.
- Import deals: fetches test deals from a HubSpot test portal with correct field mapping.
- Push call engagement: creates a Call engagement on a test Deal with title, body, and duration.
- Error handling: HubSpot API errors are logged in `crm_sync_log`.
- Token refresh: HubSpot refresh token is used to get a new access token when the current one expires.

---

#### Task 4.3: Automated CRM Write-Back Pipeline

**What:** Build the automated CRM sync job that runs after every call analysis completion. It writes the AI summary, action items, and next steps to the associated CRM opportunity/deal record without any rep action. Log every sync operation to `crm_sync_log`.

**Design:**

```typescript
// packages/pipeline/src/jobs/crm-sync.ts
export async function crmSyncJob(data: { callId: string }) {
  const call = await getCallWithAnalysisAndDeals(data.callId);
  if (!call.analysis || call.deals.length === 0) return;

  for (const deal of call.deals) {
    if (!deal.crmProvider || !deal.crmObjectId) continue;

    const integration = await getActiveIntegration(call.orgId, deal.crmProvider);
    if (!integration) continue;

    const syncPayload = buildCrmPayload(call, deal);

    try {
      const provider = await getCrmProvider(integration);
      const result = await provider.pushCallActivity(deal.crmObjectId, syncPayload);

      await db.insert(crmSyncLog).values({
        integrationId: integration.id,
        callId: call.id,
        dealId: deal.id,
        syncDirection: 'push',
        objectType: 'task',
        crmObjectId: result,
        status: 'success',
        payloadSnapshot: syncPayload,
      });
    } catch (error) {
      await db.insert(crmSyncLog).values({
        integrationId: integration.id,
        callId: call.id,
        dealId: deal.id,
        syncDirection: 'push',
        objectType: 'task',
        crmObjectId: null,
        status: 'failed',
        errorMessage: error.message,
        payloadSnapshot: syncPayload,
      });
    }
  }
}

function buildCrmPayload(call: CallWithAnalysis, deal: Deal) {
  return {
    subject: `Call: ${call.title || 'Sales Call'} — ${formatDate(call.actualStart)}`,
    description: [
      '## Summary',
      call.analysis.summary.text,
      '',
      '## Action Items',
      ...call.analysis.summary.action_items.map(item => `- ${item}`),
      '',
      '## Next Steps',
      ...call.analysis.summary.next_steps.map(step => `- ${step}`),
    ].join('\n'),
    activityDate: formatDate(call.actualStart),
    durationMinutes: Math.round(call.durationSeconds / 60),
  };
}
```

**Testing:**
- After call analysis completes, a CRM sync job is automatically enqueued.
- Salesforce: a Task is created on the associated Opportunity with the call summary, action items, and next steps.
- HubSpot: a Call engagement is created on the associated Deal with the same content.
- `crm_sync_log` records a `success` entry with the CRM object ID.
- Failed sync (e.g., expired token): `crm_sync_log` records a `failed` entry with the error message.
- Retry logic: failed syncs are retried 3 times with exponential backoff.
- No duplicate syncs: re-running the sync job for the same call does not create duplicate CRM records (idempotency via sync log check).
- Calls not associated with any deal: sync is skipped gracefully (no error).

---

#### Task 4.4: Deal Import & Association

**What:** Build the deal import pipeline that pulls Opportunities/Deals from the connected CRM, creates/updates local `deals` records, and implements auto-association of calls to deals based on participant email matching.

**Design:**

```typescript
// packages/pipeline/src/jobs/deal-import.ts
export async function dealImportJob(data: { orgId: string }) {
  const integrations = await getActiveCrmIntegrations(data.orgId);

  for (const integration of integrations) {
    const provider = await getCrmProvider(integration);
    const lastSync = await getLastSyncTimestamp(integration.id, 'pull');
    const crmDeals = await provider.importDeals(lastSync);

    for (const crmDeal of crmDeals) {
      await db.insert(deals)
        .values({
          orgId: data.orgId,
          name: crmDeal.name,
          crmProvider: integration.provider,
          crmObjectId: crmDeal.id,
          stage: crmDeal.stage,
          amount: crmDeal.amount,
          closeDate: crmDeal.closeDate,
          probability: crmDeal.probability,
          accountName: crmDeal.accountName,
          ownerId: await resolveOwner(data.orgId, crmDeal.ownerEmail),
        })
        .onConflictDoUpdate({
          target: [deals.crmProvider, deals.crmObjectId],
          set: { stage: crmDeal.stage, amount: crmDeal.amount, closeDate: crmDeal.closeDate, updatedAt: new Date() },
        });
    }
  }
}

// Auto-associate calls with deals based on participant email domain matching
export async function autoAssociateCallDeal(callId: string) {
  const call = await db.query.calls.findFirst({ where: eq(calls.id, callId) });
  const externalParticipants = call!.participants.filter(p => p.type === 'external');

  for (const participant of externalParticipants) {
    if (!participant.email) continue;
    const domain = participant.email.split('@')[1];

    const matchingDeals = await db.query.deals.findMany({
      where: and(
        eq(deals.orgId, call!.orgId),
        ilike(deals.accountName, `%${domain.split('.')[0]}%`),
      ),
    });

    for (const deal of matchingDeals) {
      await db.insert(callDeals)
        .values({ callId, dealId: deal.id, associationSource: 'auto' })
        .onConflictDoNothing();
    }
  }
}
```

**Testing:**
- Deal import from Salesforce: 10 test Opportunities are imported with correct field mapping (name, stage, amount, close date).
- Deal import from HubSpot: same test with HubSpot Deals.
- Incremental import: only deals modified since the last sync are fetched (verify with timestamp filter).
- Upsert: re-importing the same deal updates existing fields without creating duplicates.
- Auto-association: a call with an external participant from `prospect.com` is associated with a deal whose account name contains "Prospect".
- Manual association: UI allows manually linking a call to a deal (creates `call_deals` row with `association_source = 'manual'`).
- Deal list page shows imported deals with stage, amount, owner, and associated call count.

---

#### Task 4.5: Integrations Settings UI

**What:** Build the Settings > Integrations page where admins can connect/disconnect CRM (Salesforce, HubSpot) and calendar (Google, Outlook) integrations. Show connection status, last sync time, and sync error log.

**Testing:**
- Integrations page shows cards for Salesforce, HubSpot, Google Calendar, Outlook Calendar.
- Each card shows connection status (connected/disconnected), connected account email, and last sync timestamp.
- "Connect" button initiates the OAuth flow for the selected provider.
- "Disconnect" button revokes the integration and shows a confirmation dialog.
- Sync error log is accessible from each integration card (shows last 10 sync log entries with status and error messages).
- Only `admin` role users can access the Integrations page (non-admins see a "Contact your admin" message).

---

**Phase 4 Definition of Done:**
- [ ] Salesforce OAuth flow works end-to-end (connect, token refresh, disconnect)
- [ ] HubSpot OAuth flow works end-to-end
- [ ] Deal import pulls opportunities/deals from CRM and creates local records
- [ ] Auto-association links calls to deals based on participant email matching
- [ ] CRM write-back pushes call summaries and action items to CRM records automatically
- [ ] Every sync operation is logged in `crm_sync_log` with success/failure status
- [ ] Integrations settings page allows admin to manage all connections

---

### Phase 5: Methodology Scoring & Deal Intelligence

**Goal:** Automatically score calls against MEDDIC, BANT, and SPICED qualification frameworks and compute deal health scores with risk signals. At the end of this phase, every call associated with a deal has methodology scores, and the deal pipeline view shows health scores and risk indicators.

**Duration estimate:** 3-4 weeks

**Dependencies:** Phase 3, Phase 4

#### Task 5.1: MEDDIC Auto-Scoring from Transcripts

**What:** Build the LLM-powered methodology scoring job that extracts MEDDIC field values (Metrics, Economic Buyer, Decision Criteria, Decision Process, Identify Pain, Champion) from a call transcript, scores each field 0-100 with evidence quotes, and stores the result in `methodology_scores`.

**Design:**

```typescript
// packages/pipeline/src/prompts/meddic-v1.ts
export const MEDDIC_SCORING_PROMPT_V1 = `You are an expert sales methodology analyst. Score the following sales call transcript against the MEDDIC qualification framework.

For each MEDDIC field, provide:
1. A score from 0-100 (0 = not addressed at all, 100 = thoroughly covered with specific details)
2. Evidence: the exact quote(s) from the transcript that support the score
3. Gap: what information is still missing or needs to be uncovered in future calls

<transcript>
{{transcript}}
</transcript>

<deal_context>
Deal: {{deal_name}}
Stage: {{deal_stage}}
Amount: {{deal_amount}}
Previous MEDDIC scores: {{previous_scores}}
</deal_context>

Respond with a JSON object:
{
  "metrics": { "score": <0-100>, "evidence": "<quote>", "gap": "<what's missing>" },
  "economic_buyer": { "score": <0-100>, "evidence": "<quote>", "gap": "<what's missing>" },
  "decision_criteria": { "score": <0-100>, "evidence": "<quote>", "gap": "<what's missing>" },
  "decision_process": { "score": <0-100>, "evidence": "<quote>", "gap": "<what's missing>" },
  "identify_pain": { "score": <0-100>, "evidence": "<quote>", "gap": "<what's missing>" },
  "champion": { "score": <0-100>, "evidence": "<quote>", "gap": "<what's missing>" }
}`;

// packages/pipeline/src/jobs/score.ts
export async function methodologyScoringJob(data: { callId: string; dealId: string; framework: string }) {
  const transcript = await getTranscriptForCall(data.callId);
  const deal = await db.query.deals.findFirst({ where: eq(deals.id, data.dealId) });
  const previousScores = await getLatestMethodologyScore(data.dealId, data.framework);

  const prompt = selectPrompt(data.framework); // meddic-v1, bant-v1, or spiced-v1
  const filledPrompt = fillPromptTemplate(prompt, {
    transcript: formatTranscriptForLLM(transcript!.utterances),
    deal_name: deal!.name,
    deal_stage: deal!.stage,
    deal_amount: deal!.amount?.toString() || 'Unknown',
    previous_scores: previousScores ? JSON.stringify(previousScores.scores) : 'None (first scoring)',
  });

  const client = new Anthropic();
  const response = await client.messages.create({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 2048,
    messages: [{ role: 'user', content: filledPrompt }],
  });

  const scores = JSON.parse(response.content[0].text);
  const overallScore = computeOverallScore(scores, data.framework);

  await db.insert(methodologyScores).values({
    callId: data.callId,
    dealId: data.dealId,
    orgId: deal!.orgId,
    framework: data.framework,
    overallScore,
    scores,
    llmModel: 'claude-sonnet-4-20250514',
    llmPromptVersion: `${data.framework}-v1`,
    scoredAt: new Date(),
  });
}
```

**Testing:**
- A test transcript with clear MEDDIC signals scores high on covered fields (>70) and low on uncovered fields (<30).
- Evidence quotes are actual text from the transcript (not fabricated by the LLM).
- Gap descriptions are specific and actionable ("Need to identify the economic buyer — no C-level stakeholder has been mentioned").
- Overall score is a weighted average of individual field scores.
- Previous scores are included in the prompt context (verify that scoring improves with accumulated deal context).
- A transcript with zero MEDDIC signals produces scores near 0 for all fields.
- BANT scoring produces 4 fields (budget, authority, need, timeline) with the same evidence/gap structure.
- SPICED scoring produces 5 fields (situation, pain, impact, critical event, decision).
- Custom framework support: an org-defined custom framework with custom field names produces scores for those fields.

---

#### Task 5.2: Deal Risk Signal Detection

**What:** Build the deal risk detection engine that analyzes conversation patterns across all calls for a deal and generates risk signals: ghosting (no calls in 14+ days), single-threaded (only one contact engaged), pricing objection frequency trend, champion departure, and engagement drop.

**Design:**

```typescript
// packages/pipeline/src/jobs/risk-detect.ts
export async function dealRiskDetectionJob(data: { dealId: string }) {
  const deal = await db.query.deals.findFirst({ where: eq(deals.id, data.dealId) });
  const callHistory = await getCallHistoryForDeal(data.dealId);
  const currentSignals: RiskSignal[] = [];

  // Ghosting: no calls in 14+ days for active deals
  if (deal!.outcome === null) {
    const lastCallDate = callHistory[0]?.actualStart;
    const daysSinceLastCall = lastCallDate
      ? Math.floor((Date.now() - lastCallDate.getTime()) / (1000 * 60 * 60 * 24))
      : Infinity;

    if (daysSinceLastCall >= 14) {
      currentSignals.push({
        type: 'ghosting',
        severity: daysSinceLastCall >= 30 ? 'critical' : 'high',
        description: `No calls in ${daysSinceLastCall} days. Last call: ${formatDate(lastCallDate)}.`,
        evidenceCallId: callHistory[0]?.id,
      });
    }
  }

  // Single-threaded: only one external contact across all calls
  const uniqueExternalContacts = new Set(
    callHistory.flatMap(c => c.participants.filter(p => p.type === 'external').map(p => p.email))
  );
  if (uniqueExternalContacts.size === 1 && callHistory.length >= 2) {
    currentSignals.push({
      type: 'single_threaded',
      severity: 'high',
      description: `Only one external contact (${[...uniqueExternalContacts][0]}) across ${callHistory.length} calls. Multi-threading recommended.`,
    });
  }

  // Pricing objection trend: increasing mentions across recent calls
  const pricingMentions = detectPricingObjectionTrend(callHistory);
  if (pricingMentions.trend === 'increasing') {
    currentSignals.push({
      type: 'pricing_objection_trend',
      severity: 'medium',
      description: `Pricing objections increasing: ${pricingMentions.recent} mentions in last 3 calls vs. ${pricingMentions.earlier} in prior calls.`,
    });
  }

  // Update deal risk snapshot
  const healthScore = computeDealHealthScore(deal!, callHistory, currentSignals);
  await db.update(deals).set({
    riskSnapshot: {
      active_signals: currentSignals,
      health_score: healthScore.overall,
      conversation_score: healthScore.conversation,
      engagement_score: healthScore.engagement,
      methodology_score: healthScore.methodology,
      scored_at: new Date().toISOString(),
    },
    updatedAt: new Date(),
  }).where(eq(deals.id, data.dealId));
}
```

**Testing:**
- A deal with no calls in 14 days generates a `ghosting` signal with `high` severity.
- A deal with no calls in 30+ days generates a `ghosting` signal with `critical` severity.
- A deal with only one external contact across 3+ calls generates a `single_threaded` signal.
- A deal with increasing pricing objection mentions generates a `pricing_objection_trend` signal.
- A healthy deal (recent calls, multiple contacts, no objection trends) generates zero risk signals.
- Deal health score is 0-100 and correlates inversely with active risk signal count and severity.
- Risk signals are stored in `deals.risk_snapshot` JSONB and rendered on the deal detail page.
- Risk detection runs automatically after every call analysis completion for associated deals.
- Won/lost deals do not generate new risk signals.

---

#### Task 5.3: Deal Pipeline & Detail UI

**What:** Build the Deals list page (pipeline board view and table view), deal detail page (methodology scores, risk signals, health score, associated calls, contact map), and methodology score visualization (radar chart for MEDDIC/BANT/SPICED).

**Testing:**
- Pipeline board view shows deals grouped by stage (columns) with health score badges.
- Table view shows deals with sortable columns: name, stage, amount, health score, days since last call.
- Deal detail page shows: methodology score radar chart, risk signals as color-coded alerts, associated calls list, and contact map.
- MEDDIC radar chart shows 6 axes with scores 0-100; hovering an axis shows the evidence quote.
- Risk signals display with severity-appropriate colors (green/yellow/orange/red).
- Health score trend shows the last 4 scores as a mini sparkline.
- Filtering: deals can be filtered by stage, owner, health score range, and active risk signal types.
- Clicking a call in the associated calls list navigates to the call detail page.

---

**Phase 5 Definition of Done:**
- [ ] MEDDIC, BANT, and SPICED auto-scoring from transcripts with evidence quotes
- [ ] Methodology scores stored in `methodology_scores` table and displayed as radar charts
- [ ] Deal risk signals detect ghosting, single-threading, and pricing objection trends
- [ ] Deal health scores combine conversation, engagement, and methodology signals
- [ ] Deal pipeline board and table views with health score indicators
- [ ] Deal detail page shows methodology scores, risk signals, calls, and contacts
- [ ] Scoring runs automatically after every call analysis for associated deals

---

### Phase 6: Keyword Trackers & Entity Detection

**Goal:** Enable organizations to define custom keyword and topic trackers (competitor names, objection phrases, product names) and detect entities (people, organizations, money, dates) across all calls. At the end of this phase, users can create trackers and see trend reports of how often tracked terms appear across calls.

**Duration estimate:** 2 weeks

**Dependencies:** Phase 3

#### Task 6.1: Tracker Configuration & Matching Engine

**What:** Build the tracker CRUD (create/update/delete trackers with keywords, categories, and active status) and the matching engine that scans every transcript for tracker keyword matches and stores results in `call_analysis.tracker_matches` JSONB.

**Design:**

```typescript
// packages/pipeline/src/jobs/tracker-match.ts
export async function trackerMatchJob(data: { callId: string; transcriptId: string }) {
  const transcript = await db.query.transcripts.findFirst({ where: eq(transcripts.id, data.transcriptId) });
  const call = await db.query.calls.findFirst({ where: eq(calls.id, data.callId) });
  const trackers = await db.query.trackers.findMany({
    where: and(eq(trackers.orgId, call!.orgId), eq(trackers.isActive, true)),
  });

  const matches: TrackerMatch[] = [];

  for (const tracker of trackers) {
    const trackerMatches: { text: string; start_ms: number; end_ms: number; utterance_seq: number }[] = [];

    for (const utterance of transcript!.utterances) {
      for (const keyword of tracker.keywords) {
        const regex = new RegExp(`\\b${escapeRegex(keyword)}\\b`, 'gi');
        if (regex.test(utterance.text)) {
          trackerMatches.push({
            text: utterance.text,
            start_ms: utterance.start_ms,
            end_ms: utterance.end_ms,
            utterance_seq: utterance.seq,
          });
        }
      }
    }

    if (trackerMatches.length > 0) {
      matches.push({
        tracker_id: tracker.id,
        tracker_name: tracker.name,
        category: tracker.category,
        matches: trackerMatches,
      });
    }
  }

  await db.update(callAnalysis).set({
    trackerMatches: matches,
    updatedAt: new Date(),
  }).where(eq(callAnalysis.callId, data.callId));
}
```

**Testing:**
- A tracker with keyword "Gong" detects mentions of "Gong" in a test transcript and records the matching utterance text and timestamps.
- Case-insensitive matching: "gong", "GONG", and "Gong" all match.
- Word boundary matching: "ongoing" does not match the keyword "Gong".
- Multiple trackers: if 3 trackers have matches in one call, all 3 are recorded in `tracker_matches`.
- No matches: a tracker with no keyword hits in a transcript produces zero matches (not an error).
- Tracker CRUD: admin can create, edit, deactivate, and delete trackers from the Settings > Trackers page.
- Deactivated trackers are not included in the matching run.

---

#### Task 6.2: Entity Detection Display & Tracker Trend Reports

**What:** Display detected entities (from AssemblyAI or LLM analysis) on the call detail page. Build a tracker trends page showing keyword frequency over time (daily/weekly) with drill-down to specific calls.

**Testing:**
- Entities (people, organizations, competitors, money amounts) display as inline highlights in the transcript viewer.
- Clicking an entity shows a tooltip with entity type and confidence score.
- Tracker trends page shows a line chart of keyword frequency per week for the last 12 weeks.
- Drill-down: clicking a data point on the trend chart shows the specific calls where that keyword was mentioned.
- Filter by tracker category (competitor, objection, product, custom).
- Competitor mention summary: a card showing the top 5 most-mentioned competitors with trend arrows.

---

**Phase 6 Definition of Done:**
- [ ] Organizations can create and manage keyword trackers
- [ ] Tracker matching engine scans every transcript and records matches
- [ ] Tracker trend reports show keyword frequency over time
- [ ] Entity detection highlights appear inline in the transcript viewer
- [ ] Competitor mention summary card on the Analytics page

---

### Phase 7: Coaching Engine

**Goal:** Build the coaching infrastructure: per-call coaching moments (specific call segments flagged for improvement or positive reinforcement), per-rep coaching scorecards (rolling 30-day performance metrics), and the manager coaching dashboard. At the end of this phase, managers can see per-rep performance trends and drill into specific call moments for coaching conversations.

**Duration estimate:** 3-4 weeks

**Dependencies:** Phase 5

#### Task 7.1: Coaching Moment Detection

**What:** Build the LLM-powered coaching moment detection that identifies specific call segments where the rep did something well (strong close, excellent discovery question) or poorly (missed objection, excessive monologue, failed to establish next steps), and generates actionable coaching suggestions.

**Design:**

```typescript
// packages/pipeline/src/prompts/coaching-moments-v1.ts
export const COACHING_MOMENTS_PROMPT_V1 = `You are an expert sales coach. Review the following call transcript and identify specific coaching moments — both positive (things the rep did well) and areas for improvement.

For each moment, provide:
1. type: one of 'strong_discovery', 'strong_close', 'strong_objection_handling', 'missed_discovery', 'weak_objection_handling', 'excessive_monologue', 'missed_next_steps', 'competitor_response', 'strong_rapport'
2. severity: 'positive' for good moments, 'info' for neutral observations, 'warning' for areas to improve, 'critical' for significant missed opportunities
3. start_ms and end_ms: the timestamp range of the relevant section
4. description: what happened and why it matters
5. suggestion: specific, actionable coaching advice for the rep

<transcript>
{{transcript}}
</transcript>

<rep_context>
Rep: {{rep_name}}
Coaching goals: {{coaching_goals}}
Common patterns from previous calls: {{previous_patterns}}
</rep_context>

Respond with a JSON array of coaching moments. Include 3-8 moments per call. Always include at least one positive moment.`;
```

**Testing:**
- A test call with a clear 90-second monologue generates a `excessive_monologue` coaching moment with `warning` severity.
- A test call with a strong discovery question generates a `strong_discovery` moment with `positive` severity.
- Each coaching moment has a valid `start_ms`/`end_ms` range that maps to actual transcript content.
- Suggestions are specific and actionable (not generic advice like "be better at discovery").
- At least one positive moment is always included (even in poor-quality calls).
- Rep coaching goals (from `users.profile`) are included in the prompt context.
- Coaching moments are stored in `coaching_moments` table with correct call and user associations.

---

#### Task 7.2: Coaching Scorecards

**What:** Build the scorecard generation job that computes rolling 30-day performance metrics per rep: average talk ratio, question rate, monologue length, methodology adherence, and trend direction. Store in `coaching_scorecards`.

**Design:**

```typescript
// packages/pipeline/src/jobs/scorecard.ts
export async function generateScorecardJob(data: { userId: string; periodEnd: Date }) {
  const periodStart = new Date(data.periodEnd);
  periodStart.setDate(periodStart.getDate() - 30);

  const userCalls = await getCallsForUserInPeriod(data.userId, periodStart, data.periodEnd);
  const previousScorecard = await getLatestScorecard(data.userId, periodStart);

  const metrics = {
    talk_ratio: { avg: average(userCalls.map(c => getTalkRatio(c, data.userId))), benchmark: 0.40 },
    question_rate: { avg: average(userCalls.map(c => getQuestionRate(c, data.userId))), benchmark: 2.0 },
    monologue_avg_seconds: { avg: average(userCalls.map(c => getAvgMonologue(c))), benchmark: 60 },
    patience_score: { avg: average(userCalls.map(c => c.analysis?.analytics?.patience_score || 0)), benchmark: 0.75 },
    next_step_clarity: { avg: average(userCalls.map(c => c.analysis?.analytics?.next_step_clarity_score || 0)), benchmark: 0.80 },
    methodology_adherence_pct: computeMethodologyAdherence(userCalls),
  };

  // Add trend vs previous period
  for (const key of Object.keys(metrics)) {
    const prev = previousScorecard?.metrics?.[key]?.avg;
    metrics[key].trend = prev ? (metrics[key].avg > prev ? 'improving' : metrics[key].avg < prev ? 'declining' : 'stable') : 'stable';
  }

  await db.insert(coachingScorecardsTable).values({
    orgId: (await db.query.users.findFirst({ where: eq(users.id, data.userId) }))!.orgId,
    userId: data.userId,
    periodStart,
    periodEnd: data.periodEnd,
    callsAnalyzed: userCalls.length,
    metrics,
  });
}
```

**Testing:**
- A rep with 10 calls in the last 30 days gets a scorecard with all metrics populated.
- Talk ratio average is correct (manually verified against test data).
- Trend direction: a rep whose talk ratio improved from 0.55 to 0.42 shows "improving" trend.
- A rep with zero calls in the period gets no scorecard (not a scorecard with zero values).
- Scorecards are generated weekly (scheduled job) and on-demand from the coaching dashboard.
- Benchmark values are configurable per organization (from `organizations.settings.coaching_criteria`).

---

#### Task 7.3: Coaching Dashboard UI

**What:** Build the coaching dashboard: manager view showing all reps with scorecard summaries, trend arrows, and outstanding coaching moments. Per-rep detail page with metric charts (30-day trend lines), coaching moments timeline, and methodology adherence history.

**Testing:**
- Coaching dashboard lists all reps on the manager's team with scorecard summary (talk ratio, question rate, methodology adherence, trend arrows).
- Reps are sortable by any scorecard metric.
- Color coding: metrics better than benchmark are green, within 10% are yellow, worse are red.
- Per-rep detail page shows 30-day trend line charts for each metric.
- Coaching moments timeline shows all moments from the last 30 days with severity color coding.
- Clicking a coaching moment navigates to the call detail page, scrolled to the relevant transcript segment.
- Manager can add notes to coaching moments (stored in `coaching_moments.reviewed_by` and `reviewed_at`).
- Only managers and admins can access the coaching dashboard (reps can see their own scorecard but not their teammates').

---

**Phase 7 Definition of Done:**
- [ ] Coaching moments identified per call with type, severity, timestamps, and suggestions
- [ ] Coaching scorecards computed per rep with rolling 30-day metrics and trends
- [ ] Manager coaching dashboard with team overview and per-rep drill-down
- [ ] Coaching moments link to specific transcript positions in the call detail page
- [ ] Managers can mark coaching moments as reviewed and add notes

---

### Phase 8: Notifications & Collaboration

**Goal:** Deliver timely notifications for call completions, risk alerts, and coaching moments via in-app, email, and Slack. Enable call sharing (clips, links, playlists) and commenting for async coaching workflows.

**Duration estimate:** 2 weeks

**Dependencies:** Phase 1

#### Task 8.1: Notification System

**What:** Build the multi-channel notification system that delivers alerts for: call processed (summary available), deal risk detected, coaching moment identified, and CRM sync failure. Support in-app notifications, email, and Slack webhook delivery.

**Design:**

```typescript
// packages/pipeline/src/jobs/notify.ts
export async function notifyJob(data: {
  orgId: string;
  userId: string;
  type: NotificationType;
  title: string;
  body: string;
  referenceType: string;
  referenceId: string;
}) {
  const user = await db.query.users.findFirst({ where: eq(users.id, data.userId) });
  const prefs = user!.profile.notification_prefs || { email: true, slack: true, in_app: true };

  const delivery: Record<string, { delivered_at: string }> = {};

  // Always deliver in-app
  delivery.in_app = { delivered_at: new Date().toISOString() };

  // Email
  if (prefs.email) {
    await sendEmail(user!.email, data.title, data.body);
    delivery.email = { delivered_at: new Date().toISOString() };
  }

  // Slack
  if (prefs.slack) {
    const slackIntegration = await getSlackIntegration(data.orgId);
    if (slackIntegration) {
      await sendSlackMessage(slackIntegration, user!.email, data.title, data.body);
      delivery.slack = { delivered_at: new Date().toISOString() };
    }
  }

  await db.insert(notifications).values({
    orgId: data.orgId,
    userId: data.userId,
    notificationType: data.type,
    title: data.title,
    body: data.body,
    referenceType: data.referenceType,
    referenceId: data.referenceId,
    delivery,
  });
}
```

**Testing:**
- Call completion triggers a notification to the call creator with the summary preview.
- Risk signal detection triggers a notification to the deal owner.
- Coaching moment triggers a notification to the rep and their manager.
- In-app notification bell shows unread count and notification list.
- Clicking a notification navigates to the relevant page (call detail, deal detail, coaching moment).
- Email notification: verify email is sent with correct content (use a mock SMTP server in test).
- Slack notification: verify Slack webhook payload is correct (mock the webhook endpoint).
- User can configure notification preferences (enable/disable email and Slack per notification type).
- Marking a notification as read decrements the unread count.

---

#### Task 8.2: Call Sharing & Comments

**What:** Enable users to share calls via link (with optional expiry), create clips (time-bounded segments), and add timestamped comments on calls for async coaching.

**Testing:**
- Share link: generates a unique URL that allows viewing the call without authentication (if share type is "public link").
- Share link with expiry: link becomes invalid after the expiry date.
- Clip creation: user selects a start and end time in the audio player, creates a clip with a note.
- Clip sharing: clip URL plays only the selected segment of the call.
- Comments: users can add timestamped comments on the call detail page.
- Clicking a comment timestamp seeks the audio player to that position.
- Coaching comments: managers can mark a comment as a coaching note (visually distinct from regular comments).
- Delete: users can delete their own comments; admins can delete any comment.

---

**Phase 8 Definition of Done:**
- [ ] Multi-channel notifications (in-app, email, Slack) for call completions, risk alerts, and coaching moments
- [ ] User notification preferences (per-channel, per-type)
- [ ] Call sharing via link with optional expiry
- [ ] Call clips with time-bounded segments
- [ ] Timestamped comments on calls

---

### Phase 9: Win/Loss Analytics

**Goal:** Build the win/loss analysis engine that synthesizes conversation patterns across closed deals to surface why deals are won or lost. At the end of this phase, managers can view cohort-level win/loss patterns and drill into specific deal comparisons.

**Duration estimate:** 2-3 weeks

**Dependencies:** Phase 7

#### Task 9.1: Win/Loss Pattern Synthesis

**What:** Build the LLM-powered win/loss analysis that processes all calls from closed-won and closed-lost deals to identify statistically significant patterns: topics that correlate with wins, objection types that correlate with losses, MEDDIC field gaps in lost deals, and talk-pattern differences between won and lost cohorts.

**Design:**

```typescript
// packages/pipeline/src/jobs/win-loss-analysis.ts
export async function winLossAnalysisJob(data: { orgId: string }) {
  const closedDeals = await db.query.deals.findMany({
    where: and(eq(deals.orgId, data.orgId), isNotNull(deals.outcome)),
  });

  const wonDeals = closedDeals.filter(d => d.outcome === 'won');
  const lostDeals = closedDeals.filter(d => d.outcome === 'lost');

  // Aggregate methodology scores for won vs. lost
  const wonScores = await aggregateMethodologyScores(wonDeals.map(d => d.id));
  const lostScores = await aggregateMethodologyScores(lostDeals.map(d => d.id));

  // Aggregate talk patterns for won vs. lost
  const wonPatterns = await aggregateTalkPatterns(wonDeals.map(d => d.id));
  const lostPatterns = await aggregateTalkPatterns(lostDeals.map(d => d.id));

  // LLM synthesis of qualitative patterns
  const client = new Anthropic();
  const synthesis = await client.messages.create({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 4096,
    messages: [{
      role: 'user',
      content: buildWinLossPrompt(wonDeals, lostDeals, wonScores, lostScores, wonPatterns, lostPatterns),
    }],
  });

  // Store analysis results (implementation depends on chosen storage approach)
}
```

**Testing:**
- With 10+ closed deals (5 won, 5 lost), the analysis produces statistically meaningful patterns.
- Methodology score comparison: average MEDDIC scores for won deals are higher than lost deals (validate with test data).
- Talk pattern comparison: won deals have higher interactivity scores and lower monologue lengths (validate with test data).
- LLM synthesis produces 3-5 actionable insights (e.g., "Lost deals had 40% lower champion scores — reps should prioritize champion identification earlier").
- Loss reasons are categorized (pricing, competition, timing, champion departure, no decision).
- Edge cases: fewer than 5 closed deals shows "Insufficient data for analysis" message.

---

#### Task 9.2: Win/Loss Dashboard UI

**What:** Build the Analytics > Win/Loss page with cohort comparison charts (MEDDIC won vs. lost, talk patterns won vs. lost), loss reason distribution, and LLM-generated insight cards.

**Testing:**
- Bar chart comparing average MEDDIC field scores for won vs. lost deals.
- Talk pattern comparison chart (talk ratio, question rate, monologue length) for won vs. lost.
- Loss reason pie chart with drill-down to specific lost deals.
- LLM insight cards display synthesized patterns with supporting evidence.
- Date range filter: analysis can be scoped to a specific time period.
- Rep filter: analysis can be scoped to a specific rep or team.
- Export: results can be exported as PDF or CSV.

---

**Phase 9 Definition of Done:**
- [ ] Win/loss analysis produces cohort-level pattern comparisons
- [ ] Methodology scores, talk patterns, and loss reasons are compared between won and lost deals
- [ ] LLM-generated insights surface actionable patterns
- [ ] Win/loss dashboard with comparison charts and insight cards
- [ ] Filters by date range, rep, and team

---

### Phase 10: Admin, Compliance & Hardening

**Goal:** Build the administrative features, compliance tooling, and production hardening required for enterprise deployment. At the end of this phase, the platform is ready for production use with proper access controls, data retention, audit logging, and monitoring.

**Duration estimate:** 3-4 weeks

**Dependencies:** Phase 8

#### Task 10.1: Team & User Management

**What:** Build the admin UI for managing users (invite, deactivate, change role), teams (create, assign members, set manager), and organization settings (default methodology, recording preferences, data retention policy).

**Testing:**
- Admin can invite users by email; invited user receives an email with a signup link.
- Admin can change a user's role (rep, manager, admin, viewer).
- Admin can deactivate a user (deactivated users cannot log in but their historical data is preserved).
- Admin can create teams, assign members, and designate a manager.
- Organization settings page allows configuring: default methodology framework, recording retention days, consent mode, bot name, and CRM auto-sync toggle.
- Non-admin users cannot access user management or organization settings pages.

---

#### Task 10.2: Data Retention & GDPR Compliance

**What:** Implement automated data retention policies: delete recordings after the configured retention period, handle right-to-erasure (GDPR Article 17) requests, and provide data export (GDPR Article 20 — data portability).

**Design:**

```typescript
// packages/pipeline/src/jobs/retention.ts
export async function retentionEnforcementJob() {
  // Find recordings past their retention date
  const expiredRecordings = await db.execute(sql`
    SELECT c.id as call_id, c.recording->>'storage_path' as path
    FROM calls c
    WHERE c.recording IS NOT NULL
      AND (c.recording->>'retention_until')::timestamptz < now()
  `);

  for (const recording of expiredRecordings) {
    await deleteFromStorage(recording.path);
    await db.update(calls).set({
      recording: null,
      updatedAt: new Date(),
    }).where(eq(calls.id, recording.call_id));

    await db.insert(auditLog).values({
      orgId: recording.org_id,
      actorType: 'system',
      action: 'recording.retention_expired',
      resourceType: 'call',
      resourceId: recording.call_id,
      changes: { recording: { old: 'present', new: 'deleted' } },
    });
  }
}

export async function dataErasureJob(data: { email: string; orgId: string }) {
  // Remove all PII for the specified email across all tables
  // Consent records, participant entries, contact entries, etc.
  // Preserve anonymized analytics data for aggregate reporting
}
```

**Testing:**
- A recording with `retention_until` in the past is deleted from S3/MinIO by the retention job.
- After deletion, the call record remains but `recording` JSONB is null.
- Audit log records the deletion event.
- GDPR erasure: requesting erasure for an email removes the person's name and email from all participant records, deal contacts, and consent records.
- After erasure, the person appears as "Deleted User" in transcripts and participant lists.
- Data export: generates a ZIP file containing all data associated with a user (calls they participated in, transcripts, coaching moments) in JSON format.
- Retention job runs daily as a scheduled BullMQ job.

---

#### Task 10.3: Audit Logging & Monitoring

**What:** Ensure all state-changing operations are recorded in the `audit_log` table. Set up application monitoring with structured logging, error tracking, and basic dashboards for system health (job queue depth, ASR processing time, CRM sync failure rate).

**Testing:**
- Login events are logged (user_id, timestamp, IP address).
- Integration connect/disconnect events are logged.
- CRM sync operations are logged (already via `crm_sync_log`; verify `audit_log` also records them).
- Data deletion events (recording retention, GDPR erasure) are logged.
- Settings changes are logged with old and new values.
- Audit log is queryable by admin from the Settings > Audit Log page.
- Structured logging outputs JSON to stdout (compatible with log aggregation services).
- Health check endpoint (`/api/health`) returns 200 with database, Redis, and S3 connectivity status.
- BullMQ dashboard (Bull Board or similar) is accessible to admins for monitoring job queue depth and failures.

---

#### Task 10.4: API Documentation & Transcript Export

**What:** Document the REST API using OpenAPI 3.1 spec. Implement transcript export in WebVTT and SRT formats. Implement call data export as JSON.

**Testing:**
- OpenAPI spec is served at `/api/docs` and renders in Swagger UI.
- All public endpoints are documented with request/response schemas.
- Transcript export: GET `/api/calls/:id/transcript?format=vtt` returns a valid WebVTT file.
- Transcript export: GET `/api/calls/:id/transcript?format=srt` returns a valid SRT file.
- JSON export: GET `/api/calls/:id/export` returns the full call record with transcript, analysis, and methodology scores.
- API authentication uses Bearer tokens (API keys generated from the Settings > API page).

---

**Phase 10 Definition of Done:**
- [ ] User and team management with role-based access
- [ ] Data retention policies automatically enforce recording deletion
- [ ] GDPR right-to-erasure removes PII while preserving anonymized analytics
- [ ] Audit log records all state-changing operations
- [ ] Health check endpoint and monitoring dashboard
- [ ] OpenAPI 3.1 documentation for all REST endpoints
- [ ] Transcript export in WebVTT and SRT formats

---

### Phase 11: Real-Time Coaching (Backlog)

**Goal:** Enable live whisper coaching during active calls: real-time transcription with AI-surfaced battlecards, methodology prompts, and objection responses. This is the most technically complex feature and depends on low-latency streaming infrastructure.

**Duration estimate:** 4-6 weeks

**Dependencies:** Phase 7, Phase 10

#### Task 11.1: Real-Time Transcription Stream

**What:** Implement a live transcription pipeline using Recall.ai's real-time transcript webhooks or direct WebSocket connection to the ASR provider. Stream partial utterances to the frontend via Server-Sent Events (SSE) or WebSocket.

**Design:**

```typescript
// packages/pipeline/src/realtime/stream.ts
export class RealtimeTranscriptStream {
  private ws: WebSocket;
  private sseClients: Map<string, Response> = new Map();

  async handleRealtimeUtterance(data: {
    callId: string;
    speaker: string;
    text: string;
    isFinal: boolean;
    startMs: number;
    endMs: number;
  }) {
    // Broadcast to all connected SSE clients for this call
    const clientKey = `call:${data.callId}`;
    this.broadcastToClients(clientKey, {
      type: 'utterance',
      data: {
        speaker: data.speaker,
        text: data.text,
        isFinal: data.isFinal,
        startMs: data.startMs,
      },
    });

    // If final utterance, trigger real-time coaching analysis
    if (data.isFinal) {
      await this.triggerRealtimeCoaching(data);
    }
  }

  private async triggerRealtimeCoaching(utterance: RealtimeUtterance) {
    // Analyze the last N utterances for coaching triggers
    // e.g., competitor mention -> surface battlecard
    // e.g., pricing objection -> surface ROI calculator
    // e.g., long monologue -> nudge "ask a question"
  }
}
```

**Testing:**
- Real-time transcription events from Recall.ai arrive within 2 seconds of speech.
- Partial (non-final) utterances are displayed in the UI with a "typing" indicator.
- Final utterances replace partials with the corrected text.
- SSE connection reconnects automatically on disconnect.
- Latency: total time from speech to UI display is under 3 seconds.
- Load test: 10 concurrent calls streaming simultaneously without degradation.

---

#### Task 11.2: Live Coaching Overlay

**What:** Build the in-call coaching panel that surfaces contextual suggestions: battlecards when competitors are mentioned, methodology prompts when MEDDIC gaps are detected, objection response templates when pricing objections are detected, and monologue alerts when the rep speaks for >60 seconds without a pause.

**Testing:**
- Competitor mention triggers a battlecard display within 3 seconds.
- Pricing objection triggers an ROI template suggestion.
- 60-second monologue triggers a "Ask a question" nudge.
- Suggestions are dismissible and do not re-trigger for the same event in the same call.
- The coaching panel does not interfere with the call audio or video.
- Suggestions are logged for post-call review.

---

**Phase 11 Definition of Done:**
- [ ] Real-time transcription stream with <3 second latency
- [ ] Live coaching panel with battlecard, methodology, and monologue alerts
- [ ] Coaching suggestions are contextual and non-repetitive
- [ ] Real-time stream handles 10+ concurrent calls

---

### Phase 12: Self-Hosted & Multilingual (Backlog)

**Goal:** Enable self-hosted deployment for regulated industries (financial services, healthcare, defense) and improve multilingual transcription accuracy for non-North-American accents.

**Duration estimate:** 4-6 weeks

**Dependencies:** Phase 10

#### Task 12.1: Self-Hosted Deployment Package

**What:** Package the entire application (web app, pipeline workers, PostgreSQL, Redis, MinIO, Whisper model) as a Docker Compose or Kubernetes Helm chart for on-premises deployment. Replace cloud-dependent services (AssemblyAI, Recall.ai) with self-hosted alternatives (Whisper + pyannote.audio, custom meeting bots).

**Testing:**
- Helm chart deploys successfully on a clean Kubernetes cluster.
- All components start and pass health checks.
- Recording -> transcription -> analysis pipeline works entirely within the cluster (no external API calls).
- Audio data never leaves the cluster boundary (verify with network traffic analysis).
- Upgrade path: Helm chart supports rolling updates without data loss.
- Documentation: deployment guide covers prerequisites, configuration, and troubleshooting.

---

#### Task 12.2: Multilingual Transcription

**What:** Fine-tune Whisper models on sales call datasets for underserved languages and accents: LATAM Spanish, Southeast Asian English, DACH German, and MENA Arabic. Implement language detection and automatic model selection.

**Testing:**
- Transcription accuracy for LATAM Spanish sales calls meets a defined WER (Word Error Rate) threshold (e.g., <15%).
- Automatic language detection correctly identifies the call language from the first 30 seconds of audio.
- The correct language-specific model is selected automatically.
- Fallback: if a language-specific model is not available, the general multilingual model is used.
- Performance: multilingual models maintain acceptable processing speed (< 2x real-time factor).

---

**Phase 12 Definition of Done:**
- [ ] Self-hosted deployment via Helm chart with no external API dependencies
- [ ] Multilingual transcription for at least 3 additional languages beyond English
- [ ] Automatic language detection and model selection
- [ ] Deployment documentation for regulated industry requirements

---

## Summary

| Phase | Name | Duration | Dependencies | Priority |
|-------|------|----------|-------------|----------|
| 1 | Foundation | 2-3 weeks | None | Critical |
| 2 | Call Capture & Transcription | 3-4 weeks | Phase 1 | Critical |
| 3 | AI Analysis Pipeline | 2-3 weeks | Phase 2 | Critical |
| 4 | CRM Integration | 2-3 weeks | Phase 2 | Critical |
| 5 | Methodology Scoring & Deal Intelligence | 3-4 weeks | Phase 3, 4 | Critical |
| 6 | Keyword Trackers & Entity Detection | 2 weeks | Phase 3 | High |
| 7 | Coaching Engine | 3-4 weeks | Phase 5 | High |
| 8 | Notifications & Collaboration | 2 weeks | Phase 1 | High |
| 9 | Win/Loss Analytics | 2-3 weeks | Phase 7 | Medium |
| 10 | Admin, Compliance & Hardening | 3-4 weeks | Phase 8 | High |
| 11 | Real-Time Coaching | 4-6 weeks | Phase 7, 10 | Backlog |
| 12 | Self-Hosted & Multilingual | 4-6 weeks | Phase 10 | Backlog |

**Total estimated duration (Phases 1-10):** 24-34 weeks
**Total with backlog phases (11-12):** 32-46 weeks

**Critical path to MVP:** Phase 1 -> Phase 2 -> Phase 3 -> Phase 5 = 10-14 weeks to first usable product with methodology scoring and deal intelligence.
