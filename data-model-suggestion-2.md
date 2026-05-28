# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Sales Call Intelligence · Created: 2026-05-12

## Philosophy

This model treats every meaningful action as an immutable event. Instead of storing the "current state" of a deal, call, or coaching scorecard in mutable rows, the system appends timestamped events to an append-only event store. The current state is derived by replaying events (or, in practice, by maintaining materialised read models that are updated asynchronously via event projections). This is the Command Query Responsibility Segregation (CQRS) pattern: writes go to the event store, reads come from purpose-built projections.

This pattern is used by financial trading systems (every trade is an immutable event), healthcare EHR systems (every clinical observation is an event), and audit-heavy compliance platforms. Gong's internal architecture likely uses a variant of this — their Snowflake data cloud export contains append-only call transcript records and immutable conversation analytics, suggesting an event-sourced write path.

For a sales call intelligence platform, the event-sourced approach is particularly compelling because: (a) full audit trails are regulatory requirements (GDPR Article 17 requires knowing exactly what data existed and when); (b) temporal queries are core to the product ("what was the MEDDIC score on the day the proposal was sent?"); (c) coaching analytics require longitudinal pattern analysis across a rep's entire history; and (d) AI model reprocessing is common — when a better LLM becomes available, you want to replay all transcripts through new analysis without losing the original scores.

**Best for:** Teams building a platform where complete audit trails, temporal queries, AI model version management, and the ability to reprocess historical data through improved models are high priorities.

**Trade-offs:**
- (+) Complete, immutable audit trail — every change is recorded with timestamp and actor
- (+) Temporal queries are trivial: replay events up to any point in time to reconstruct state
- (+) AI model versioning is clean: each analysis run is a separate event, old and new coexist
- (+) Reprocessing is safe: replay transcripts through new models without losing originals
- (+) Event stream enables real-time analytics pipelines (push to Kafka, stream to dashboards)
- (-) Higher complexity: developers must understand event sourcing and projection patterns
- (-) Read model maintenance: every new query pattern may require a new projection
- (-) Eventually consistent: read models lag behind the event store by milliseconds to seconds
- (-) Storage growth: events are never deleted (by design), requiring archival strategies
- (-) Debugging requires understanding of event replay, not just "look at the current row"

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| W3C WebVTT | Transcript utterances stored as events with WebVTT-compatible timing (`start_ms`/`end_ms`); projections can emit VTT format directly |
| MEDDIC / BANT / SPICED | Methodology scores stored as `methodology_scored` events with framework-specific payloads; any framework supported via event type discrimination |
| ISO 3166-1 | Jurisdiction codes in `consent_given` and `consent_revoked` events |
| GDPR Article 17 | Right to erasure implemented via `data_erasure_requested` events that trigger projection cleanup while preserving the erasure event itself for compliance proof |
| OCSF (Open Cybersecurity Schema Framework) | Event schema structure inspired by OCSF's `activity_id`, `category_uid`, `class_uid` pattern for structured event classification |
| RFC 6749 (OAuth 2.0) | Integration token lifecycle tracked as events (`integration_connected`, `token_refreshed`, `integration_revoked`) |
| SOC 2 | Immutable event store provides the complete activity log required for SOC 2 Type II audit evidence |

---

## Event Store (Source of Truth)

```sql
-- ============================================================
-- EVENT STORE — The single source of truth
-- ============================================================
-- All state changes are recorded here as immutable events.
-- Read models (projections) are derived from this store.

CREATE TABLE events (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,            -- aggregate ID (call_id, deal_id, user_id, org_id)
    stream_type     VARCHAR(50) NOT NULL,     -- 'call', 'deal', 'user', 'organization', 'integration'
    event_type      VARCHAR(100) NOT NULL,    -- e.g., 'call.recording_started', 'deal.methodology_scored'
    event_version   INT NOT NULL,             -- per-stream sequence number for ordering and optimistic concurrency
    org_id          UUID NOT NULL,            -- tenant isolation
    actor_id        UUID,                     -- user or system that caused the event (NULL for system events)
    actor_type      VARCHAR(20) NOT NULL DEFAULT 'system', -- 'user', 'system', 'integration', 'ai_agent'
    occurred_at     TIMESTAMPTZ NOT NULL,     -- when the event actually happened (business time)
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(), -- when the event was written (system time)
    payload         JSONB NOT NULL,           -- event-specific data (see examples below)
    metadata        JSONB NOT NULL DEFAULT '{}', -- correlation IDs, causation IDs, AI model versions
    schema_version  INT NOT NULL DEFAULT 1,   -- payload schema version for forward compatibility
    UNIQUE (stream_id, event_version)         -- optimistic concurrency control
);

-- Partition by month for manageable table sizes
-- CREATE TABLE events_2026_05 PARTITION OF events FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');

CREATE INDEX idx_events_stream ON events(stream_id, event_version);
CREATE INDEX idx_events_type ON events(event_type);
CREATE INDEX idx_events_org ON events(org_id);
CREATE INDEX idx_events_occurred ON events(occurred_at);
CREATE INDEX idx_events_stream_type ON events(stream_type, occurred_at);

-- Aggregate version tracking for optimistic concurrency
CREATE TABLE aggregates (
    stream_id       UUID PRIMARY KEY,
    stream_type     VARCHAR(50) NOT NULL,
    org_id          UUID NOT NULL,
    current_version INT NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Event Type Catalogue

```sql
-- ============================================================
-- EVENT TYPE REFERENCE (not a table — documentation of event_type values)
-- ============================================================

-- ORGANIZATION EVENTS
-- 'org.created'                    payload: { name, slug, plan_tier }
-- 'org.plan_changed'              payload: { old_tier, new_tier, max_seats }
-- 'org.settings_updated'          payload: { changed_keys, new_values }

-- USER EVENTS
-- 'user.created'                  payload: { email, full_name, role }
-- 'user.role_changed'             payload: { old_role, new_role }
-- 'user.deactivated'              payload: { reason }
-- 'user.team_assigned'            payload: { team_id, team_name }

-- INTEGRATION EVENTS
-- 'integration.connected'         payload: { provider, config }
-- 'integration.token_refreshed'   payload: { provider, expires_at }
-- 'integration.revoked'           payload: { provider, reason }

-- CALL EVENTS
-- 'call.scheduled'                payload: { title, platform, scheduled_start, participants }
-- 'call.recording_started'        payload: { platform_meeting_id, bot_id }
-- 'call.participant_joined'       payload: { name, email, company, participant_type }
-- 'call.participant_left'         payload: { participant_id, duration_seconds }
-- 'call.recording_ended'          payload: { duration_seconds, recording_path }
-- 'call.consent_given'            payload: { participant_id, jurisdiction, method }
-- 'call.consent_revoked'          payload: { participant_id, jurisdiction, reason }

-- TRANSCRIPT EVENTS
-- 'transcript.processing_started' payload: { asr_provider, asr_model }
-- 'transcript.utterance_produced' payload: { speaker_label, sequence, start_ms, end_ms, text, confidence }
-- 'transcript.completed'          payload: { word_count, confidence_avg, processing_time_ms }
-- 'transcript.failed'             payload: { error_code, error_message }

-- ANALYSIS EVENTS
-- 'analysis.summary_generated'    payload: { summary_text, key_topics, action_items, next_steps, llm_model }
-- 'analysis.analytics_computed'   payload: { talk_ratios, question_counts, monologue_max, patience, energy }
-- 'analysis.entities_detected'    payload: { entities: [{ type, text, start_ms, end_ms }] }
-- 'analysis.tracker_matched'      payload: { tracker_id, tracker_name, matched_text, utterance_seq }
-- 'analysis.sentiment_scored'     payload: { utterances: [{ seq, sentiment, score }] }

-- METHODOLOGY EVENTS (framework-agnostic via payload discrimination)
-- 'deal.methodology_scored'       payload: { framework: 'meddic', scores: { metrics: 80, economic_buyer: 60, ... }, overall: 72, evidence: {...}, llm_model }
-- 'deal.methodology_scored'       payload: { framework: 'bant', scores: { budget: 90, authority: 70, ... }, overall: 78, evidence: {...}, llm_model }
-- 'deal.methodology_scored'       payload: { framework: 'spiced', scores: { situation: 85, pain: 90, ... }, overall: 82, evidence: {...}, llm_model }

-- DEAL EVENTS
-- 'deal.created'                  payload: { name, crm_provider, crm_object_id, stage, amount, currency }
-- 'deal.stage_changed'            payload: { old_stage, new_stage, probability }
-- 'deal.call_associated'          payload: { call_id, association_source }
-- 'deal.contact_added'            payload: { name, email, role_in_deal }
-- 'deal.risk_detected'            payload: { signal_type, severity, description, evidence_call_id }
-- 'deal.risk_resolved'            payload: { signal_type, resolved_by }
-- 'deal.health_scored'            payload: { score, conversation_score, engagement_score, methodology_score }
-- 'deal.won'                      payload: { final_amount, close_date }
-- 'deal.lost'                     payload: { loss_reason, final_stage }

-- COACHING EVENTS
-- 'coaching.moment_identified'    payload: { call_id, moment_type, severity, start_ms, end_ms, description, suggestion }
-- 'coaching.moment_reviewed'      payload: { moment_id, reviewed_by, feedback }
-- 'coaching.scorecard_generated'  payload: { period_start, period_end, calls_analyzed, avg_scores, trend }

-- CRM SYNC EVENTS
-- 'crm.sync_pushed'              payload: { provider, object_type, crm_object_id, fields_updated }
-- 'crm.sync_pulled'              payload: { provider, object_type, crm_object_id, fields_received }
-- 'crm.sync_failed'              payload: { provider, object_type, error_code, error_message }

-- DATA GOVERNANCE EVENTS
-- 'data.erasure_requested'        payload: { subject_email, scope, legal_basis }
-- 'data.erasure_completed'        payload: { records_deleted, recordings_purged }
-- 'data.retention_expired'        payload: { recording_id, retention_policy }
```

## Read Model Projections (Materialised Views for Queries)

```sql
-- ============================================================
-- READ MODEL: Current Organization State
-- ============================================================

CREATE TABLE rm_organizations (
    id              UUID PRIMARY KEY,
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL,
    max_seats       INT NOT NULL,
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL,
    -- Projection metadata
    last_event_id   UUID NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE rm_users (
    id              UUID PRIMARY KEY,
    org_id          UUID NOT NULL,
    email           VARCHAR(320) NOT NULL,
    full_name       VARCHAR(255) NOT NULL,
    role            VARCHAR(50) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    team_ids        UUID[] DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL,
    last_event_id   UUID NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_users_org ON rm_users(org_id);

-- ============================================================
-- READ MODEL: Call Details (denormalized for fast reads)
-- ============================================================

CREATE TABLE rm_calls (
    id              UUID PRIMARY KEY,
    org_id          UUID NOT NULL,
    title           VARCHAR(500),
    direction       VARCHAR(10),
    call_type       VARCHAR(30),
    platform        VARCHAR(30),
    actual_start    TIMESTAMPTZ NOT NULL,
    actual_end      TIMESTAMPTZ,
    duration_seconds INT,
    language_code   VARCHAR(10),
    status          VARCHAR(20) NOT NULL,
    created_by      UUID,
    -- Denormalized participant summary
    participant_count INT DEFAULT 0,
    internal_participants JSONB DEFAULT '[]', -- [{id, name, email, talk_ratio}]
    external_participants JSONB DEFAULT '[]', -- [{id, name, email, company, title, talk_ratio}]
    -- Denormalized transcript summary
    has_transcript  BOOLEAN DEFAULT false,
    transcript_word_count INT,
    transcript_confidence DECIMAL(5,4),
    -- Denormalized AI summary
    summary_text    TEXT,
    key_topics      TEXT[],
    action_items    TEXT[],
    next_steps      TEXT[],
    -- Denormalized analytics
    longest_monologue_seconds INT,
    question_count_internal INT,
    question_count_external INT,
    competitor_mentions TEXT[],
    -- Recording info
    has_recording   BOOLEAN DEFAULT false,
    recording_path  TEXT,
    -- Consent status
    all_consented   BOOLEAN,
    -- Associated deals
    deal_ids        UUID[] DEFAULT '{}',
    -- Projection metadata
    last_event_id   UUID NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_calls_org ON rm_calls(org_id);
CREATE INDEX idx_rm_calls_start ON rm_calls(actual_start);
CREATE INDEX idx_rm_calls_status ON rm_calls(status);
CREATE INDEX idx_rm_calls_created_by ON rm_calls(created_by);

-- ============================================================
-- READ MODEL: Full Transcript (optimised for search and playback)
-- ============================================================

CREATE TABLE rm_transcript_utterances (
    id              UUID PRIMARY KEY,
    call_id         UUID NOT NULL,
    org_id          UUID NOT NULL,
    speaker_label   VARCHAR(20) NOT NULL,
    speaker_name    VARCHAR(255),             -- resolved from participant mapping
    speaker_type    VARCHAR(20),              -- 'internal', 'external'
    sequence_num    INT NOT NULL,
    start_ms        INT NOT NULL,
    end_ms          INT NOT NULL,
    text            TEXT NOT NULL,
    confidence      DECIMAL(5,4),
    sentiment       VARCHAR(10),
    sentiment_score DECIMAL(5,4),
    last_event_id   UUID NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_utterances_call ON rm_transcript_utterances(call_id, sequence_num);
CREATE INDEX idx_rm_utterances_org ON rm_transcript_utterances(org_id);
CREATE INDEX idx_rm_utterances_text ON rm_transcript_utterances USING gin(to_tsvector('english', text));

-- ============================================================
-- READ MODEL: Deal Dashboard (denormalized for pipeline views)
-- ============================================================

CREATE TABLE rm_deals (
    id              UUID PRIMARY KEY,
    org_id          UUID NOT NULL,
    name            VARCHAR(500) NOT NULL,
    crm_provider    VARCHAR(20),
    crm_object_id   VARCHAR(255),
    stage           VARCHAR(100),
    amount          DECIMAL(15,2),
    currency_code   VARCHAR(3),
    close_date      DATE,
    probability     DECIMAL(5,2),
    outcome         VARCHAR(20),
    loss_reason     VARCHAR(255),
    owner_id        UUID,
    owner_name      VARCHAR(255),             -- denormalized
    account_name    VARCHAR(255),
    -- Denormalized contacts
    contacts        JSONB DEFAULT '[]',       -- [{name, email, title, role_in_deal}]
    champion_name   VARCHAR(255),             -- extracted from contacts for quick display
    economic_buyer_name VARCHAR(255),
    -- Denormalized latest methodology scores
    active_methodology VARCHAR(20),           -- 'meddic', 'bant', 'spiced'
    latest_methodology_score INT,             -- overall score from latest scoring event
    latest_methodology_detail JSONB,          -- full score breakdown
    methodology_trend VARCHAR(10),            -- 'improving', 'stable', 'declining'
    -- Denormalized risk signals
    active_risk_count INT DEFAULT 0,
    highest_risk_severity VARCHAR(10),
    risk_signals    JSONB DEFAULT '[]',       -- [{type, severity, description, detected_at}]
    -- Denormalized health score
    health_score    INT,
    health_trend    VARCHAR(10),
    -- Activity metrics
    total_calls     INT DEFAULT 0,
    last_call_date  TIMESTAMPTZ,
    days_since_last_call INT,
    -- Projection metadata
    last_event_id   UUID NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_deals_org ON rm_deals(org_id);
CREATE INDEX idx_rm_deals_owner ON rm_deals(owner_id);
CREATE INDEX idx_rm_deals_stage ON rm_deals(stage);
CREATE INDEX idx_rm_deals_outcome ON rm_deals(outcome);
CREATE INDEX idx_rm_deals_health ON rm_deals(health_score);

-- ============================================================
-- READ MODEL: Coaching Dashboard (per-rep aggregated view)
-- ============================================================

CREATE TABLE rm_coaching_profiles (
    user_id         UUID PRIMARY KEY,
    org_id          UUID NOT NULL,
    full_name       VARCHAR(255) NOT NULL,
    team_ids        UUID[],
    -- Current period aggregates (rolling 30 days)
    calls_30d       INT DEFAULT 0,
    avg_talk_ratio_30d DECIMAL(5,4),
    avg_question_rate_30d DECIMAL(5,4),
    avg_monologue_30d DECIMAL(8,2),
    avg_patience_30d DECIMAL(5,4),
    avg_next_step_clarity_30d DECIMAL(5,4),
    methodology_adherence_30d DECIMAL(5,2),
    -- Trend vs previous 30 days
    talk_ratio_trend VARCHAR(10),
    question_rate_trend VARCHAR(10),
    methodology_trend VARCHAR(10),
    -- Outstanding coaching moments
    unreviewed_moments_count INT DEFAULT 0,
    latest_coaching_moments JSONB DEFAULT '[]', -- last 5 moments [{call_id, type, severity, description, created_at}]
    -- Win rate correlation
    win_rate_30d    DECIMAL(5,2),
    deals_won_30d   INT DEFAULT 0,
    deals_lost_30d  INT DEFAULT 0,
    -- Projection metadata
    last_event_id   UUID NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_coaching_org ON rm_coaching_profiles(org_id);

-- ============================================================
-- READ MODEL: Tracker Analytics (keyword/topic trends)
-- ============================================================

CREATE TABLE rm_tracker_trends (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    tracker_id      UUID NOT NULL,
    tracker_name    VARCHAR(255) NOT NULL,
    tracker_category VARCHAR(50) NOT NULL,
    period_date     DATE NOT NULL,            -- daily rollup
    hit_count       INT NOT NULL DEFAULT 0,
    unique_calls    INT NOT NULL DEFAULT 0,
    sample_matches  JSONB DEFAULT '[]',       -- [{call_id, matched_text, timestamp_ms}] last 3
    last_event_id   UUID NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tracker_id, period_date)
);

CREATE INDEX idx_rm_tracker_trends_org ON rm_tracker_trends(org_id);
CREATE INDEX idx_rm_tracker_trends_date ON rm_tracker_trends(period_date);
```

## Projection Engine Infrastructure

```sql
-- ============================================================
-- PROJECTION INFRASTRUCTURE
-- ============================================================

-- Tracks which events each projection has processed (checkpoint)
CREATE TABLE projection_checkpoints (
    projection_name VARCHAR(100) PRIMARY KEY,  -- 'rm_calls', 'rm_deals', 'rm_coaching_profiles', etc.
    last_event_id   UUID NOT NULL,
    last_occurred_at TIMESTAMPTZ NOT NULL,
    events_processed BIGINT NOT NULL DEFAULT 0,
    last_error      TEXT,
    status          VARCHAR(20) NOT NULL DEFAULT 'running', -- 'running', 'paused', 'rebuilding', 'error'
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Dead letter queue for events that fail projection processing
CREATE TABLE projection_dead_letters (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    projection_name VARCHAR(100) NOT NULL,
    event_id        UUID NOT NULL REFERENCES events(event_id),
    error_message   TEXT NOT NULL,
    retry_count     INT NOT NULL DEFAULT 0,
    max_retries     INT NOT NULL DEFAULT 5,
    next_retry_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dead_letters_projection ON projection_dead_letters(projection_name);
CREATE INDEX idx_dead_letters_retry ON projection_dead_letters(next_retry_at) WHERE retry_count < max_retries;
```

## Example: Temporal Query (Time Travel)

```sql
-- ============================================================
-- EXAMPLE: "What was the MEDDIC score for deal X on March 15?"
-- ============================================================

-- Replay methodology_scored events for this deal up to the target date
SELECT
    e.occurred_at,
    e.payload->>'framework' AS framework,
    (e.payload->'scores') AS scores,
    (e.payload->>'overall')::INT AS overall_score,
    e.payload->>'llm_model' AS scored_by
FROM events e
WHERE e.stream_id = '{{deal_id}}'
  AND e.event_type = 'deal.methodology_scored'
  AND e.payload->>'framework' = 'meddic'
  AND e.occurred_at <= '2026-03-15T23:59:59Z'
ORDER BY e.occurred_at DESC
LIMIT 1;

-- ============================================================
-- EXAMPLE: "Show all state changes for deal X in chronological order"
-- ============================================================

SELECT
    e.event_type,
    e.occurred_at,
    e.actor_id,
    e.payload,
    e.metadata
FROM events e
WHERE e.stream_id = '{{deal_id}}'
  AND e.stream_type = 'deal'
ORDER BY e.event_version ASC;

-- ============================================================
-- EXAMPLE: "How many calls did rep Y make per week over the last quarter?"
-- ============================================================

SELECT
    date_trunc('week', e.occurred_at) AS week,
    COUNT(*) AS calls
FROM events e
WHERE e.event_type = 'call.recording_started'
  AND e.payload->>'created_by' = '{{user_id}}'
  AND e.occurred_at >= now() - INTERVAL '3 months'
GROUP BY date_trunc('week', e.occurred_at)
ORDER BY week;

-- ============================================================
-- EXAMPLE: "Compare AI analysis from two different model versions"
-- ============================================================

SELECT
    e.occurred_at,
    e.payload->>'llm_model' AS model,
    e.metadata->>'prompt_version' AS prompt_version,
    (e.payload->'scores') AS scores,
    (e.payload->>'overall')::INT AS overall
FROM events e
WHERE e.stream_id = '{{deal_id}}'
  AND e.event_type = 'deal.methodology_scored'
  AND e.payload->>'framework' = 'meddic'
ORDER BY e.occurred_at DESC;
-- Returns multiple rows: one per model version that scored this deal
```

## Example: Event Append (Write Path)

```sql
-- ============================================================
-- EXAMPLE: Recording a new methodology score (write path)
-- ============================================================

-- 1. Read current aggregate version
SELECT current_version FROM aggregates WHERE stream_id = '{{deal_id}}';
-- Returns: 14

-- 2. Append event with optimistic concurrency
INSERT INTO events (stream_id, stream_type, event_type, event_version, org_id, actor_id, actor_type, occurred_at, payload, metadata)
VALUES (
    '{{deal_id}}',
    'deal',
    'deal.methodology_scored',
    15,  -- current_version + 1
    '{{org_id}}',
    NULL,
    'ai_agent',
    now(),
    '{
        "framework": "meddic",
        "call_id": "{{call_id}}",
        "scores": {
            "metrics": 85,
            "economic_buyer": 60,
            "decision_criteria": 75,
            "decision_process": 40,
            "identify_pain": 90,
            "champion": 70
        },
        "evidence": {
            "metrics": "Customer mentioned 30% reduction in onboarding time...",
            "economic_buyer": "VP Sales referenced but not yet on a call...",
            "champion": "Sarah has been actively pushing internally..."
        },
        "overall": 70,
        "llm_model": "claude-sonnet-4",
        "prompt_version": "v2.3"
    }'::JSONB,
    '{
        "correlation_id": "{{processing_job_id}}",
        "causation_id": "{{transcript_completed_event_id}}"
    }'::JSONB
);
-- The UNIQUE(stream_id, event_version) constraint ensures no concurrent writer
-- can insert version 15 if another already did → optimistic concurrency

-- 3. Update aggregate version
UPDATE aggregates SET current_version = 15, updated_at = now() WHERE stream_id = '{{deal_id}}';

-- 4. The projection engine asynchronously picks up this event and updates rm_deals
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 2 | events (partitioned by month), aggregates |
| Projection Infrastructure | 2 | projection_checkpoints, projection_dead_letters |
| Read Model: Organizations & Users | 2 | rm_organizations, rm_users |
| Read Model: Calls & Transcripts | 2 | rm_calls, rm_transcript_utterances |
| Read Model: Deals | 1 | rm_deals (heavily denormalized) |
| Read Model: Coaching | 1 | rm_coaching_profiles |
| Read Model: Analytics | 1 | rm_tracker_trends |
| **Total** | **11** | Plus monthly event partitions |

---

## Key Design Decisions

1. **Single event table with JSONB payloads, not separate tables per event type.** All events go into one `events` table with the `event_type` column discriminating the payload structure. This simplifies the write path (one INSERT target), enables cross-type queries ("show me everything that happened to this deal"), and avoids DDL changes when new event types are added. The trade-off is that payload validation must happen in the application layer, not via SQL constraints.

2. **Bi-temporal timestamps: `occurred_at` vs `recorded_at`.** Every event records both when it logically happened (business time) and when it was written to the database (system time). This distinction matters for: backdated corrections, event replay, and audit compliance. A CRM sync event might have `occurred_at` = when the deal stage changed in Salesforce, but `recorded_at` = when our system processed the webhook.

3. **Methodology scoring is framework-agnostic.** Rather than separate event types per methodology, a single `deal.methodology_scored` event type uses the `payload.framework` field to discriminate between MEDDIC, BANT, SPICED, or any future framework. Adding a new methodology requires zero schema changes — just a new payload variant.

4. **Read models are heavily denormalized.** The `rm_deals` projection includes contacts, risk signals, methodology scores, and health scores all in one row. This means deal list pages and dashboard views require a single SELECT with no JOINs. The trade-off is that the projection must process events from multiple streams (deal events, call events, coaching events) to maintain the denormalized view.

5. **Projection checkpoints enable safe restart and rebuild.** Each projection tracks the last event it processed. If the system restarts, it resumes from the checkpoint. If a projection's logic changes (e.g., new field added to `rm_deals`), the checkpoint is reset to zero, and the projection replays all events to rebuild from scratch.

6. **`metadata` field carries correlation and causation IDs.** Every event includes a `correlation_id` (which user request or job triggered this chain of events) and a `causation_id` (which specific prior event caused this one). This enables full causal tracing: "the `deal.methodology_scored` event was caused by the `transcript.completed` event, which was caused by the `call.recording_ended` event."

7. **Event versioning (`schema_version`) for forward compatibility.** When the payload structure for an event type changes (e.g., adding a new field to `deal.methodology_scored`), the `schema_version` is incremented. Projection code handles both old and new versions, enabling zero-downtime schema evolution without data migration.

8. **Monthly event partitioning strategy.** The `events` table is designed for partitioning by month using PostgreSQL declarative partitioning. This keeps individual partition sizes manageable (a 50-rep team generates ~5,000-10,000 events/month), enables efficient time-range queries, and allows archiving old partitions to cold storage without affecting hot data performance.
