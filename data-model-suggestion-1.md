# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Sales Call Intelligence · Created: 2026-05-12

## Philosophy

This model follows classical relational database design: every distinct concept gets its own table, relationships are enforced via foreign keys, and data integrity is guaranteed at the database level. Each methodology framework (MEDDIC, BANT, SPICED) has dedicated scoring tables with typed columns, and transcript storage is fully normalized down to the utterance level with speaker attribution.

Real-world systems that use this pattern include Salesforce's internal data model (Opportunity, Contact, Account, Task as separate objects with declared relationships), Gong's Snowflake data cloud export (CALL_TRANSCRIPTS, CALLS, USERS as separate tables), and traditional CRM schemas. The approach prioritizes query flexibility and referential integrity over write speed.

**Best for:** Teams building a long-lived platform where data integrity, complex cross-entity reporting (e.g., "show me all deals where the champion was mentioned in fewer than 3 calls"), and CRM-grade query flexibility are paramount.

**Trade-offs:**
- (+) Full referential integrity — no orphaned records, no inconsistent states
- (+) Straightforward SQL queries for any combination of entities
- (+) Easy to add indexes for new query patterns without schema changes
- (+) Well-understood by any developer; no specialized patterns to learn
- (-) High table count (~35-40 tables) increases migration complexity
- (-) Adding a new methodology framework requires DDL changes (new columns or tables)
- (-) Transcript storage at utterance level creates high row counts (thousands per call)
- (-) Schema rigidity — jurisdiction-specific consent fields or customer-specific coaching criteria require ALTER TABLE

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| W3C WebVTT | Transcript utterances stored with `start_ms` / `end_ms` timestamps matching WebVTT cue timing; export pipeline reconstructs VTT from utterance rows |
| MEDDIC / MEDDPICC | Dedicated `methodology_score_meddic` table with typed columns for each MEDDIC field (metrics, economic_buyer, decision_criteria, decision_process, identify_pain, champion) |
| BANT | Dedicated `methodology_score_bant` table with columns for budget, authority, need, timeline |
| SPICED | Dedicated `methodology_score_spiced` table with columns for situation, pain, impact, critical_event, decision |
| ISO 3166-1 | `jurisdictions` reference table for consent routing; `consent_records.jurisdiction_code` references ISO 3166-1 alpha-2 |
| OAuth 2.0 (RFC 6749) | `integrations` and `oauth_tokens` tables store per-tenant OAuth credentials for CRM and conferencing platforms |
| GDPR / CCPA | `consent_records` table with full audit trail of recording consent per participant per call |
| IAB Taxonomy | `topics` reference table aligned with IAB Content Taxonomy for topic classification of transcript segments |
| OpenAPI 3.1 | All table structures map directly to OpenAPI resource definitions for the public REST API |

---

## Organization & Multi-Tenancy

```sql
-- ============================================================
-- ORGANIZATION & MULTI-TENANCY
-- ============================================================

CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'trial',  -- 'trial', 'starter', 'professional', 'enterprise'
    max_seats       INT NOT NULL DEFAULT 10,
    settings        JSONB NOT NULL DEFAULT '{}',            -- org-level config (default methodology, timezone, etc.)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    email           VARCHAR(320) NOT NULL,
    full_name       VARCHAR(255) NOT NULL,
    role            VARCHAR(50) NOT NULL DEFAULT 'rep',     -- 'admin', 'manager', 'rep', 'viewer'
    is_active       BOOLEAN NOT NULL DEFAULT true,
    avatar_url      TEXT,
    timezone        VARCHAR(50) DEFAULT 'UTC',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, email)
);

CREATE INDEX idx_users_org_id ON users(org_id);
CREATE INDEX idx_users_email ON users(email);

CREATE TABLE teams (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    manager_id      UUID REFERENCES users(id) ON DELETE SET NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE team_members (
    team_id         UUID NOT NULL REFERENCES teams(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (team_id, user_id)
);
```

## Authentication & Integrations

```sql
-- ============================================================
-- AUTHENTICATION & INTEGRATIONS
-- ============================================================

CREATE TABLE auth_sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_hash      VARCHAR(64) NOT NULL UNIQUE,
    expires_at      TIMESTAMPTZ NOT NULL,
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_auth_sessions_user_id ON auth_sessions(user_id);
CREATE INDEX idx_auth_sessions_expires ON auth_sessions(expires_at);

CREATE TABLE integrations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    provider        VARCHAR(50) NOT NULL,    -- 'salesforce', 'hubspot', 'zoom', 'teams', 'google_meet', 'slack'
    status          VARCHAR(20) NOT NULL DEFAULT 'active',  -- 'active', 'expired', 'revoked'
    config          JSONB NOT NULL DEFAULT '{}',             -- provider-specific config (instance URL, etc.)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, provider)
);

CREATE TABLE oauth_tokens (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    integration_id  UUID NOT NULL REFERENCES integrations(id) ON DELETE CASCADE,
    access_token    TEXT NOT NULL,           -- encrypted at rest
    refresh_token   TEXT,                    -- encrypted at rest
    token_type      VARCHAR(20) NOT NULL DEFAULT 'Bearer',
    scope           TEXT,
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_oauth_tokens_integration ON oauth_tokens(integration_id);
```

## Calls & Recordings

```sql
-- ============================================================
-- CALLS & RECORDINGS
-- ============================================================

CREATE TABLE calls (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    title           VARCHAR(500),
    direction       VARCHAR(10) NOT NULL DEFAULT 'unknown',  -- 'inbound', 'outbound', 'unknown'
    call_type       VARCHAR(30) NOT NULL DEFAULT 'external', -- 'external', 'internal', 'demo', 'discovery', 'follow_up'
    platform        VARCHAR(30),             -- 'zoom', 'teams', 'google_meet', 'phone', 'webex'
    platform_meeting_id VARCHAR(255),        -- external meeting ID from the platform
    scheduled_start TIMESTAMPTZ,
    actual_start    TIMESTAMPTZ NOT NULL,
    actual_end      TIMESTAMPTZ,
    duration_seconds INT,
    language_code   VARCHAR(10) DEFAULT 'en',  -- ISO 639-1
    status          VARCHAR(20) NOT NULL DEFAULT 'scheduled', -- 'scheduled','recording','processing','completed','failed'
    created_by      UUID REFERENCES users(id) ON DELETE SET NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_calls_org_id ON calls(org_id);
CREATE INDEX idx_calls_actual_start ON calls(actual_start);
CREATE INDEX idx_calls_status ON calls(status);
CREATE INDEX idx_calls_created_by ON calls(created_by);

CREATE TABLE call_participants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE,
    user_id         UUID REFERENCES users(id) ON DELETE SET NULL,  -- NULL if external participant
    participant_type VARCHAR(20) NOT NULL,    -- 'internal', 'external'
    role            VARCHAR(30),             -- 'host', 'presenter', 'attendee'
    name            VARCHAR(255) NOT NULL,
    email           VARCHAR(320),
    company         VARCHAR(255),
    title           VARCHAR(255),            -- job title
    speaker_label   VARCHAR(20),             -- diarization speaker ID (e.g., 'SPEAKER_00')
    talk_time_seconds INT DEFAULT 0,
    talk_ratio      DECIMAL(5,4),            -- 0.0000 to 1.0000
    joined_at       TIMESTAMPTZ,
    left_at         TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_call_participants_call ON call_participants(call_id);
CREATE INDEX idx_call_participants_user ON call_participants(user_id);

CREATE TABLE recordings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE,
    storage_provider VARCHAR(30) NOT NULL,    -- 's3', 'gcs', 'azure_blob', 'local'
    storage_path    TEXT NOT NULL,
    format          VARCHAR(10) NOT NULL,     -- 'mp4', 'webm', 'wav', 'mp3'
    file_size_bytes BIGINT,
    duration_seconds INT,
    checksum_sha256 VARCHAR(64),
    retention_until TIMESTAMPTZ,              -- GDPR/CCPA retention policy
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_recordings_call ON recordings(call_id);
```

## Consent Management

```sql
-- ============================================================
-- CONSENT MANAGEMENT (GDPR / CCPA / Two-Party Consent)
-- ============================================================

CREATE TABLE jurisdictions (
    code            VARCHAR(10) PRIMARY KEY,  -- ISO 3166-1 alpha-2 or state code (e.g., 'US-CA')
    name            VARCHAR(255) NOT NULL,
    consent_model   VARCHAR(20) NOT NULL,     -- 'one_party', 'two_party', 'all_party', 'opt_in'
    requires_explicit_consent BOOLEAN NOT NULL DEFAULT false,
    retention_max_days INT,                   -- maximum recording retention in days, NULL = no limit
    notes           TEXT
);

CREATE TABLE consent_records (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE,
    participant_id  UUID NOT NULL REFERENCES call_participants(id) ON DELETE CASCADE,
    jurisdiction_code VARCHAR(10) NOT NULL REFERENCES jurisdictions(code),
    consent_given   BOOLEAN NOT NULL,
    consent_method  VARCHAR(30) NOT NULL,     -- 'verbal_announcement', 'button_click', 'email_prior', 'implied'
    consent_timestamp TIMESTAMPTZ NOT NULL,
    revoked_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_consent_call ON consent_records(call_id);
CREATE INDEX idx_consent_participant ON consent_records(participant_id);
```

## Transcripts

```sql
-- ============================================================
-- TRANSCRIPTS
-- ============================================================

CREATE TABLE transcripts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE,
    asr_provider    VARCHAR(30) NOT NULL,      -- 'whisper_local', 'whisper_api', 'assemblyai', 'deepgram'
    asr_model       VARCHAR(50),               -- 'large-v3', 'gpt-4o-transcribe', etc.
    language_code   VARCHAR(10) NOT NULL DEFAULT 'en',
    confidence_avg  DECIMAL(5,4),              -- average ASR confidence 0.0000–1.0000
    word_count      INT,
    status          VARCHAR(20) NOT NULL DEFAULT 'processing', -- 'processing','completed','failed'
    processing_time_ms INT,                    -- how long transcription took
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (call_id)                           -- one canonical transcript per call
);

CREATE INDEX idx_transcripts_call ON transcripts(call_id);

CREATE TABLE utterances (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    transcript_id   UUID NOT NULL REFERENCES transcripts(id) ON DELETE CASCADE,
    participant_id  UUID REFERENCES call_participants(id) ON DELETE SET NULL,
    speaker_label   VARCHAR(20) NOT NULL,      -- raw diarization label ('SPEAKER_00')
    sequence_num    INT NOT NULL,              -- ordering within transcript
    start_ms        INT NOT NULL,              -- millisecond offset from call start
    end_ms          INT NOT NULL,
    text            TEXT NOT NULL,
    confidence      DECIMAL(5,4),              -- per-utterance ASR confidence
    sentiment       VARCHAR(10),               -- 'positive', 'neutral', 'negative'
    sentiment_score DECIMAL(5,4),              -- -1.0 to 1.0
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_utterances_transcript ON utterances(transcript_id);
CREATE INDEX idx_utterances_participant ON utterances(participant_id);
CREATE INDEX idx_utterances_sequence ON utterances(transcript_id, sequence_num);

-- Full-text search on transcript content
CREATE INDEX idx_utterances_text_search ON utterances USING gin(to_tsvector('english', text));
```

## AI Analysis

```sql
-- ============================================================
-- AI ANALYSIS & SUMMARIES
-- ============================================================

CREATE TABLE call_summaries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE,
    summary_text    TEXT NOT NULL,
    key_topics      TEXT[],                   -- array of topic strings
    decisions       TEXT[],                   -- array of decision strings
    action_items    TEXT[],                   -- array of action item strings
    next_steps      TEXT[],
    llm_model       VARCHAR(50) NOT NULL,     -- 'claude-sonnet-4', 'gpt-4o', etc.
    llm_prompt_version VARCHAR(20),           -- versioned prompt template ID
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (call_id)
);

CREATE TABLE call_analytics (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE,
    -- Talk pattern metrics
    longest_monologue_seconds INT,
    question_count_internal INT,              -- questions asked by internal participants
    question_count_external INT,              -- questions asked by external participants
    filler_word_count INT,
    patience_score  DECIMAL(5,4),             -- silence handling quality 0.0–1.0
    energy_score    DECIMAL(5,4),             -- voice energy level 0.0–1.0
    interactivity_score DECIMAL(5,4),         -- turn-taking balance 0.0–1.0
    -- Competitor mentions
    competitor_mentions TEXT[],               -- competitor names detected
    -- Next step clarity
    next_step_clarity_score DECIMAL(5,4),     -- 0.0–1.0
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (call_id)
);

CREATE TABLE detected_entities (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE,
    utterance_id    UUID REFERENCES utterances(id) ON DELETE SET NULL,
    entity_type     VARCHAR(50) NOT NULL,     -- 'person', 'organization', 'product', 'money', 'date', 'competitor'
    entity_text     VARCHAR(500) NOT NULL,
    start_ms        INT,
    end_ms          INT,
    confidence      DECIMAL(5,4),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_detected_entities_call ON detected_entities(call_id);
CREATE INDEX idx_detected_entities_type ON detected_entities(entity_type);

CREATE TABLE trackers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,    -- e.g., 'Competitor: Gong', 'Objection: Pricing'
    category        VARCHAR(50) NOT NULL,     -- 'competitor', 'objection', 'topic', 'product', 'custom'
    keywords        TEXT[] NOT NULL,          -- trigger phrases
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE tracker_hits (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tracker_id      UUID NOT NULL REFERENCES trackers(id) ON DELETE CASCADE,
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE,
    utterance_id    UUID REFERENCES utterances(id) ON DELETE SET NULL,
    matched_text    TEXT NOT NULL,
    start_ms        INT,
    end_ms          INT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_tracker_hits_tracker ON tracker_hits(tracker_id);
CREATE INDEX idx_tracker_hits_call ON tracker_hits(call_id);
```

## Deals & CRM Sync

```sql
-- ============================================================
-- DEALS & CRM SYNC
-- ============================================================

CREATE TABLE deals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(500) NOT NULL,
    crm_provider    VARCHAR(20),             -- 'salesforce', 'hubspot', NULL if manual
    crm_object_id   VARCHAR(255),            -- external CRM opportunity/deal ID
    stage           VARCHAR(100),            -- current pipeline stage
    amount          DECIMAL(15,2),           -- deal value
    currency_code   VARCHAR(3) DEFAULT 'USD', -- ISO 4217
    close_date      DATE,
    probability     DECIMAL(5,2),            -- 0.00–100.00
    outcome         VARCHAR(20),             -- NULL, 'won', 'lost'
    loss_reason     VARCHAR(255),
    owner_id        UUID REFERENCES users(id) ON DELETE SET NULL,
    account_name    VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_deals_org ON deals(org_id);
CREATE INDEX idx_deals_owner ON deals(owner_id);
CREATE INDEX idx_deals_crm ON deals(crm_provider, crm_object_id);
CREATE INDEX idx_deals_stage ON deals(stage);

CREATE TABLE deal_contacts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    deal_id         UUID NOT NULL REFERENCES deals(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    email           VARCHAR(320),
    title           VARCHAR(255),
    role_in_deal    VARCHAR(50),             -- 'economic_buyer', 'champion', 'influencer', 'blocker', 'end_user'
    crm_contact_id  VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_deal_contacts_deal ON deal_contacts(deal_id);

CREATE TABLE call_deals (
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE,
    deal_id         UUID NOT NULL REFERENCES deals(id) ON DELETE CASCADE,
    association_source VARCHAR(20) NOT NULL DEFAULT 'auto', -- 'auto', 'manual', 'crm_sync'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (call_id, deal_id)
);

CREATE TABLE crm_sync_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    integration_id  UUID NOT NULL REFERENCES integrations(id) ON DELETE CASCADE,
    call_id         UUID REFERENCES calls(id) ON DELETE SET NULL,
    deal_id         UUID REFERENCES deals(id) ON DELETE SET NULL,
    sync_direction  VARCHAR(10) NOT NULL,     -- 'push', 'pull'
    object_type     VARCHAR(50) NOT NULL,     -- 'opportunity', 'deal', 'task', 'note', 'contact'
    crm_object_id   VARCHAR(255),
    status          VARCHAR(20) NOT NULL,     -- 'pending', 'success', 'failed', 'skipped'
    error_message   TEXT,
    payload_snapshot JSONB,                   -- snapshot of what was sent/received
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_crm_sync_log_integration ON crm_sync_log(integration_id);
CREATE INDEX idx_crm_sync_log_call ON crm_sync_log(call_id);
CREATE INDEX idx_crm_sync_log_status ON crm_sync_log(status);
```

## Methodology Scoring

```sql
-- ============================================================
-- METHODOLOGY SCORING
-- ============================================================

-- MEDDIC / MEDDPICC scoring per deal per call
CREATE TABLE methodology_score_meddic (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE,
    deal_id         UUID NOT NULL REFERENCES deals(id) ON DELETE CASCADE,
    -- Each field: score 0–100 indicating how well this was addressed
    metrics_score          INT CHECK (metrics_score BETWEEN 0 AND 100),
    metrics_evidence       TEXT,              -- extracted quote from transcript
    economic_buyer_score   INT CHECK (economic_buyer_score BETWEEN 0 AND 100),
    economic_buyer_evidence TEXT,
    decision_criteria_score INT CHECK (decision_criteria_score BETWEEN 0 AND 100),
    decision_criteria_evidence TEXT,
    decision_process_score INT CHECK (decision_process_score BETWEEN 0 AND 100),
    decision_process_evidence TEXT,
    identify_pain_score    INT CHECK (identify_pain_score BETWEEN 0 AND 100),
    identify_pain_evidence TEXT,
    champion_score         INT CHECK (champion_score BETWEEN 0 AND 100),
    champion_evidence      TEXT,
    -- MEDDPICC extensions (nullable for teams using MEDDIC only)
    paper_process_score    INT CHECK (paper_process_score BETWEEN 0 AND 100),
    paper_process_evidence TEXT,
    competition_score      INT CHECK (competition_score BETWEEN 0 AND 100),
    competition_evidence   TEXT,
    -- Aggregate
    overall_score          INT CHECK (overall_score BETWEEN 0 AND 100),
    llm_model              VARCHAR(50),
    scored_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at             TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_meddic_call ON methodology_score_meddic(call_id);
CREATE INDEX idx_meddic_deal ON methodology_score_meddic(deal_id);

-- BANT scoring per deal per call
CREATE TABLE methodology_score_bant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE,
    deal_id         UUID NOT NULL REFERENCES deals(id) ON DELETE CASCADE,
    budget_score    INT CHECK (budget_score BETWEEN 0 AND 100),
    budget_evidence TEXT,
    authority_score INT CHECK (authority_score BETWEEN 0 AND 100),
    authority_evidence TEXT,
    need_score      INT CHECK (need_score BETWEEN 0 AND 100),
    need_evidence   TEXT,
    timeline_score  INT CHECK (timeline_score BETWEEN 0 AND 100),
    timeline_evidence TEXT,
    overall_score   INT CHECK (overall_score BETWEEN 0 AND 100),
    llm_model       VARCHAR(50),
    scored_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bant_call ON methodology_score_bant(call_id);
CREATE INDEX idx_bant_deal ON methodology_score_bant(deal_id);

-- SPICED scoring per deal per call
CREATE TABLE methodology_score_spiced (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE,
    deal_id         UUID NOT NULL REFERENCES deals(id) ON DELETE CASCADE,
    situation_score       INT CHECK (situation_score BETWEEN 0 AND 100),
    situation_evidence    TEXT,
    pain_score            INT CHECK (pain_score BETWEEN 0 AND 100),
    pain_evidence         TEXT,
    impact_score          INT CHECK (impact_score BETWEEN 0 AND 100),
    impact_evidence       TEXT,
    critical_event_score  INT CHECK (critical_event_score BETWEEN 0 AND 100),
    critical_event_evidence TEXT,
    decision_score        INT CHECK (decision_score BETWEEN 0 AND 100),
    decision_evidence     TEXT,
    overall_score         INT CHECK (overall_score BETWEEN 0 AND 100),
    llm_model             VARCHAR(50),
    scored_at             TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at            TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_spiced_call ON methodology_score_spiced(call_id);
CREATE INDEX idx_spiced_deal ON methodology_score_spiced(deal_id);
```

## Coaching

```sql
-- ============================================================
-- COACHING
-- ============================================================

CREATE TABLE coaching_scorecards (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    calls_analyzed  INT NOT NULL DEFAULT 0,
    avg_talk_ratio  DECIMAL(5,4),
    avg_question_rate DECIMAL(5,4),          -- questions per minute
    avg_monologue_seconds DECIMAL(8,2),
    avg_patience_score DECIMAL(5,4),
    avg_next_step_clarity DECIMAL(5,4),
    methodology_adherence_pct DECIMAL(5,2),  -- % of calls with methodology scored
    trend_direction VARCHAR(10),              -- 'improving', 'stable', 'declining'
    manager_notes   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_scorecards_user ON coaching_scorecards(user_id);
CREATE INDEX idx_scorecards_period ON coaching_scorecards(period_start, period_end);

CREATE TABLE coaching_moments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,  -- the rep being coached
    moment_type     VARCHAR(50) NOT NULL,     -- 'missed_discovery', 'weak_objection_handling', 'strong_close', 'competitor_response', 'monologue'
    severity        VARCHAR(10) NOT NULL DEFAULT 'info', -- 'positive', 'info', 'warning', 'critical'
    start_ms        INT NOT NULL,
    end_ms          INT NOT NULL,
    description     TEXT NOT NULL,
    suggestion      TEXT,                     -- AI-generated coaching suggestion
    reviewed_by     UUID REFERENCES users(id),
    reviewed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_coaching_moments_call ON coaching_moments(call_id);
CREATE INDEX idx_coaching_moments_user ON coaching_moments(user_id);
CREATE INDEX idx_coaching_moments_type ON coaching_moments(moment_type);
```

## Deal Risk & Pipeline Intelligence

```sql
-- ============================================================
-- DEAL RISK & PIPELINE INTELLIGENCE
-- ============================================================

CREATE TABLE deal_risk_signals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    deal_id         UUID NOT NULL REFERENCES deals(id) ON DELETE CASCADE,
    signal_type     VARCHAR(50) NOT NULL,     -- 'ghosting', 'single_threaded', 'pricing_objection_trend', 'champion_left', 'engagement_drop', 'competitor_mentioned'
    severity        VARCHAR(10) NOT NULL,     -- 'low', 'medium', 'high', 'critical'
    description     TEXT NOT NULL,
    evidence_call_id UUID REFERENCES calls(id) ON DELETE SET NULL,
    detected_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    resolved_at     TIMESTAMPTZ,
    resolved_by     UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_risk_signals_deal ON deal_risk_signals(deal_id);
CREATE INDEX idx_risk_signals_severity ON deal_risk_signals(severity);

CREATE TABLE deal_health_scores (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    deal_id         UUID NOT NULL REFERENCES deals(id) ON DELETE CASCADE,
    score           INT NOT NULL CHECK (score BETWEEN 0 AND 100),
    conversation_score INT CHECK (conversation_score BETWEEN 0 AND 100),
    engagement_score   INT CHECK (engagement_score BETWEEN 0 AND 100),
    methodology_score  INT CHECK (methodology_score BETWEEN 0 AND 100),
    risk_factor_count  INT NOT NULL DEFAULT 0,
    scoring_model_version VARCHAR(20),
    scored_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_health_scores_deal ON deal_health_scores(deal_id);
CREATE INDEX idx_health_scores_scored_at ON deal_health_scores(scored_at);
```

## Notifications & Sharing

```sql
-- ============================================================
-- NOTIFICATIONS & SHARING
-- ============================================================

CREATE TABLE notifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    notification_type VARCHAR(50) NOT NULL,   -- 'call_processed', 'risk_detected', 'coaching_moment', 'deal_update'
    title           VARCHAR(255) NOT NULL,
    body            TEXT,
    reference_type  VARCHAR(30),              -- 'call', 'deal', 'scorecard'
    reference_id    UUID,
    is_read         BOOLEAN NOT NULL DEFAULT false,
    delivered_via   VARCHAR(20)[],            -- ['in_app', 'email', 'slack']
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_notifications_user ON notifications(user_id);
CREATE INDEX idx_notifications_unread ON notifications(user_id) WHERE is_read = false;

CREATE TABLE call_shares (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE,
    shared_by       UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    share_type      VARCHAR(20) NOT NULL,     -- 'link', 'clip', 'playlist'
    clip_start_ms   INT,                      -- for clips: start offset
    clip_end_ms     INT,                      -- for clips: end offset
    note            TEXT,
    access_token    VARCHAR(64) UNIQUE,       -- for external share links
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_call_shares_call ON call_shares(call_id);

CREATE TABLE call_comments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    timestamp_ms    INT,                      -- position in recording
    comment_text    TEXT NOT NULL,
    is_coaching     BOOLEAN NOT NULL DEFAULT false,  -- manager coaching note
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_call_comments_call ON call_comments(call_id);
```

## Row-Level Security

```sql
-- ============================================================
-- ROW-LEVEL SECURITY (Multi-Tenant Isolation)
-- ============================================================

-- Enable RLS on all tenant-scoped tables
ALTER TABLE calls ENABLE ROW LEVEL SECURITY;
ALTER TABLE deals ENABLE ROW LEVEL SECURITY;
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE transcripts ENABLE ROW LEVEL SECURITY;

-- Example policy: users can only access their organization's calls
CREATE POLICY calls_tenant_isolation ON calls
    USING (org_id = current_setting('app.current_org_id')::UUID);

CREATE POLICY deals_tenant_isolation ON deals
    USING (org_id = current_setting('app.current_org_id')::UUID);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organization & Auth | 6 | organizations, users, teams, team_members, auth_sessions, integrations |
| OAuth & Tokens | 1 | oauth_tokens |
| Calls & Recording | 3 | calls, call_participants, recordings |
| Consent | 2 | jurisdictions, consent_records |
| Transcripts | 2 | transcripts, utterances |
| AI Analysis | 5 | call_summaries, call_analytics, detected_entities, trackers, tracker_hits |
| Deals & CRM | 4 | deals, deal_contacts, call_deals, crm_sync_log |
| Methodology Scoring | 3 | methodology_score_meddic, methodology_score_bant, methodology_score_spiced |
| Coaching | 2 | coaching_scorecards, coaching_moments |
| Deal Intelligence | 2 | deal_risk_signals, deal_health_scores |
| Notifications & Sharing | 3 | notifications, call_shares, call_comments |
| **Total** | **33** | |

---

## Key Design Decisions

1. **One transcript per call (UNIQUE constraint on `transcripts.call_id`).** If re-transcription is needed (e.g., switching from Whisper to AssemblyAI), the old transcript row is replaced. Historical transcripts are not retained — the audit trail lives in the event log, not in duplicate transcripts.

2. **Separate methodology scoring tables per framework (MEDDIC, BANT, SPICED).** This provides type-safe columns with CHECK constraints and enables straightforward SQL queries like `SELECT avg(champion_score) FROM methodology_score_meddic WHERE deal_id = ?`. The trade-off is that adding a new methodology framework requires a new table and DDL migration.

3. **Utterance-level transcript storage with full-text search.** Each speaker turn is a separate row in `utterances`, enabling per-speaker queries, sentiment analysis per utterance, and GIN-indexed full-text search across all transcripts. The trade-off is high row volume (~200-500 utterances per 30-minute call).

4. **Consent records as first-class entities.** Every recording consent is tracked per participant per call, with jurisdiction reference data aligned to ISO 3166. This satisfies GDPR Article 7 (conditions for consent) and enables automated consent reporting.

5. **Deal health scores are append-only time series.** Each scoring event creates a new row in `deal_health_scores` rather than updating in place, enabling trend analysis ("how did the deal health change over the last 4 weeks?"). This is a mini time-series within a normalized model.

6. **CRM sync log provides a complete audit trail.** Every push/pull operation to Salesforce or HubSpot is logged with payload snapshots, enabling debugging of sync failures and compliance auditing.

7. **Row-Level Security for multi-tenant isolation.** PostgreSQL RLS policies enforce that all queries are automatically scoped to the current organization, providing defense-in-depth beyond application-layer authorization.

8. **Speaker label mapping via `call_participants.speaker_label`.** Diarization produces anonymous labels (SPEAKER_00, SPEAKER_01); the `call_participants` table maps these to known users or external contacts, decoupling the ASR pipeline from identity resolution.
