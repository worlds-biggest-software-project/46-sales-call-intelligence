# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Sales Call Intelligence · Created: 2026-05-12

## Philosophy

This model uses a "solid core, flexible edges" pattern: entities with stable, well-understood structures (organizations, users, calls, deals) are modeled with typed relational columns and foreign keys, while entities with variable, evolving, or framework-specific structures (methodology scores, AI analysis results, coaching criteria, transcript metadata) use JSONB columns. This hybrid approach captures 80% of the data integrity benefits of a normalized model while preserving the schema flexibility needed for rapid iteration.

This pattern is increasingly common in modern SaaS platforms. HubSpot's CRM stores core object properties relationally but allows unlimited custom properties via a flexible property store. Salesforce's custom fields operate similarly — standard fields are relational, custom fields live in a flexible metadata layer. The AssemblyAI API returns transcripts with a fixed top-level structure (`id`, `status`, `text`) but variable feature-specific JSONB blocks (`sentiment_analysis_results`, `entity_detection`, `iab_categories_result`) — exactly the hybrid pattern this model follows.

For a sales call intelligence platform, this approach is compelling because: (a) methodology frameworks vary across customers (some use MEDDIC, others BANT, others SPICED, others custom frameworks) and a JSONB approach handles all without DDL changes; (b) AI analysis outputs evolve rapidly as models improve — new insight types can be stored without migrations; (c) MVP velocity matters — the team can ship features by adding JSONB fields rather than planning schema migrations; and (d) the transcript pipeline ingests different formats from different providers (WebVTT from Zoom, JSON from AssemblyAI, SRT from Whisper) and a JSONB intermediate format normalizes them cleanly.

**Best for:** Teams building an MVP quickly, expecting rapid iteration on AI analysis features, and needing to support multiple methodology frameworks and customer-configurable scoring without per-customer schema changes.

**Trade-offs:**
- (+) Fast iteration: new AI analysis types added without DDL migrations
- (+) Framework-agnostic methodology scoring: MEDDIC, BANT, SPICED, custom — all in one table
- (+) Fewer tables (~20 vs ~33 in the normalized model): simpler to understand and operate
- (+) JSONB GIN indexes enable efficient queries on structured JSON fields
- (+) Customer-configurable: custom coaching criteria, custom trackers, custom deal fields via JSONB
- (-) Weaker type safety: JSONB fields are not validated by the database (application must validate)
- (-) Harder to write aggregate queries across JSONB fields (though PostgreSQL operators help)
- (-) JSONB columns can grow large if not managed, impacting row size and backup performance
- (-) Refactoring JSONB → relational columns later requires data migration
- (-) Developers must know PostgreSQL JSONB operators (`->`, `->>`, `@>`, `?`, `jsonb_path_query`)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| W3C WebVTT | Transcript cues stored in `transcripts.utterances` JSONB array with WebVTT-compatible timing fields |
| MEDDIC / BANT / SPICED | All stored in a single `methodology_scores` table; `framework` column selects the type; `scores` JSONB holds framework-specific fields |
| ISO 3166-1 | Consent records reference jurisdiction codes; `calls.consent_status` JSONB contains per-participant consent details |
| GDPR / CCPA | `calls.consent_status` JSONB tracks consent per participant with jurisdiction, method, and timestamp |
| IAB Taxonomy | Topic labels in `call_analysis.topics` JSONB array aligned with IAB Content Taxonomy categories |
| AssemblyAI response format | `call_analysis` JSONB structure mirrors AssemblyAI's output schema for natural mapping |
| OpenAPI 3.1 | JSONB schemas documented as OpenAPI `additionalProperties` with JSON Schema definitions |

---

## Organization & Users

```sql
-- ============================================================
-- ORGANIZATION & USERS (Relational Core)
-- ============================================================

CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan_tier       VARCHAR(50) NOT NULL DEFAULT 'trial',
    max_seats       INT NOT NULL DEFAULT 10,
    -- JSONB for org-level configuration that varies per customer
    settings        JSONB NOT NULL DEFAULT '{}'::JSONB,
    -- Example settings JSONB:
    -- {
    --   "default_methodology": "meddic",
    --   "custom_methodologies": [{"name": "MEDDICC+", "fields": ["metrics","economic_buyer","decision_criteria","decision_process","identify_pain","champion","competition","commercial_terms"]}],
    --   "timezone": "America/New_York",
    --   "recording_retention_days": 365,
    --   "consent_mode": "two_party",
    --   "crm_auto_sync": true,
    --   "coaching_criteria": [{"name": "Discovery depth", "weight": 0.3}, {"name": "Objection handling", "weight": 0.2}],
    --   "custom_deal_fields": [{"key": "competitor", "label": "Primary Competitor", "type": "text"}, {"key": "use_case", "label": "Use Case", "type": "select", "options": ["New business", "Expansion", "Renewal"]}]
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    email           VARCHAR(320) NOT NULL,
    full_name       VARCHAR(255) NOT NULL,
    role            VARCHAR(50) NOT NULL DEFAULT 'rep',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    team_ids        UUID[] DEFAULT '{}',
    -- JSONB for user preferences and profile data
    profile         JSONB NOT NULL DEFAULT '{}'::JSONB,
    -- Example profile JSONB:
    -- {
    --   "timezone": "America/Chicago",
    --   "avatar_url": "https://...",
    --   "notification_prefs": {"email": true, "slack": true, "in_app": true},
    --   "coaching_goals": ["reduce monologue length", "increase discovery questions"],
    --   "calendar_integration": "google"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, email)
);

CREATE INDEX idx_users_org ON users(org_id);
CREATE INDEX idx_users_email ON users(email);

CREATE TABLE teams (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    manager_id      UUID REFERENCES users(id) ON DELETE SET NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Integrations

```sql
-- ============================================================
-- INTEGRATIONS (Relational + JSONB config)
-- ============================================================

CREATE TABLE integrations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    provider        VARCHAR(50) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    -- JSONB for provider-specific configuration and credentials
    config          JSONB NOT NULL DEFAULT '{}'::JSONB,
    -- Example config for Salesforce:
    -- {
    --   "instance_url": "https://mycompany.my.salesforce.com",
    --   "api_version": "v66.0",
    --   "sync_objects": ["Opportunity", "Task", "Contact"],
    --   "field_mappings": {
    --     "deal_stage": "StageName",
    --     "deal_amount": "Amount",
    --     "meddic_score": "MEDDIC_Score__c"
    --   }
    -- }
    -- Credentials stored separately (encrypted):
    credentials     JSONB NOT NULL DEFAULT '{}'::JSONB,  -- encrypted at rest
    -- Example credentials:
    -- {
    --   "access_token": "encrypted:...",
    --   "refresh_token": "encrypted:...",
    --   "token_type": "Bearer",
    --   "expires_at": "2026-05-12T14:00:00Z"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, provider)
);
```

## Calls (Relational Core + JSONB Edges)

```sql
-- ============================================================
-- CALLS (Relational core with JSONB for variable data)
-- ============================================================

CREATE TABLE calls (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    title           VARCHAR(500),
    direction       VARCHAR(10) NOT NULL DEFAULT 'unknown',
    call_type       VARCHAR(30) NOT NULL DEFAULT 'external',
    platform        VARCHAR(30),
    platform_meeting_id VARCHAR(255),
    actual_start    TIMESTAMPTZ NOT NULL,
    actual_end      TIMESTAMPTZ,
    duration_seconds INT,
    language_code   VARCHAR(10) DEFAULT 'en',
    status          VARCHAR(20) NOT NULL DEFAULT 'scheduled',
    created_by      UUID REFERENCES users(id) ON DELETE SET NULL,

    -- JSONB: Participants (instead of a separate table)
    participants    JSONB NOT NULL DEFAULT '[]'::JSONB,
    -- Example participants JSONB:
    -- [
    --   {
    --     "id": "uuid",
    --     "type": "internal",
    --     "user_id": "uuid-of-rep",
    --     "name": "Alice Smith",
    --     "email": "alice@ourcompany.com",
    --     "role": "host",
    --     "speaker_label": "SPEAKER_00",
    --     "talk_time_seconds": 420,
    --     "talk_ratio": 0.35,
    --     "joined_at": "2026-05-12T10:00:00Z",
    --     "left_at": "2026-05-12T10:45:00Z"
    --   },
    --   {
    --     "id": "uuid",
    --     "type": "external",
    --     "name": "Bob Chen",
    --     "email": "bob@prospect.com",
    --     "company": "Prospect Corp",
    --     "title": "VP Engineering",
    --     "speaker_label": "SPEAKER_01",
    --     "talk_time_seconds": 540,
    --     "talk_ratio": 0.45
    --   }
    -- ]

    -- JSONB: Consent status per participant
    consent_status  JSONB NOT NULL DEFAULT '[]'::JSONB,
    -- Example consent_status JSONB:
    -- [
    --   {
    --     "participant_id": "uuid",
    --     "jurisdiction": "US-CA",
    --     "consent_model": "two_party",
    --     "consent_given": true,
    --     "method": "verbal_announcement",
    --     "timestamp": "2026-05-12T10:00:05Z"
    --   }
    -- ]

    -- JSONB: Recording metadata
    recording       JSONB,
    -- Example recording JSONB:
    -- {
    --   "storage_provider": "s3",
    --   "storage_path": "recordings/org-123/2026/05/call-abc.mp4",
    --   "format": "mp4",
    --   "file_size_bytes": 52428800,
    --   "duration_seconds": 2700,
    --   "checksum_sha256": "a1b2c3...",
    --   "retention_until": "2027-05-12T00:00:00Z"
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_calls_org ON calls(org_id);
CREATE INDEX idx_calls_start ON calls(actual_start);
CREATE INDEX idx_calls_status ON calls(status);
CREATE INDEX idx_calls_created_by ON calls(created_by);
-- GIN index on participants for querying by participant email or company
CREATE INDEX idx_calls_participants ON calls USING gin(participants jsonb_path_ops);
-- GIN index on consent for compliance queries
CREATE INDEX idx_calls_consent ON calls USING gin(consent_status jsonb_path_ops);
```

## Transcripts

```sql
-- ============================================================
-- TRANSCRIPTS (Relational header + JSONB utterance array)
-- ============================================================

CREATE TABLE transcripts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE UNIQUE,
    org_id          UUID NOT NULL,
    asr_provider    VARCHAR(30) NOT NULL,
    asr_model       VARCHAR(50),
    language_code   VARCHAR(10) NOT NULL DEFAULT 'en',
    confidence_avg  DECIMAL(5,4),
    word_count      INT,
    status          VARCHAR(20) NOT NULL DEFAULT 'processing',
    processing_time_ms INT,

    -- Full text for search (concatenated from utterances)
    full_text       TEXT,

    -- JSONB: Array of utterances (the core transcript content)
    utterances      JSONB NOT NULL DEFAULT '[]'::JSONB,
    -- Example utterances JSONB:
    -- [
    --   {
    --     "seq": 1,
    --     "speaker_label": "SPEAKER_00",
    --     "speaker_name": "Alice Smith",
    --     "start_ms": 0,
    --     "end_ms": 12500,
    --     "text": "Thanks for joining today. I wanted to walk through how we can help with your onboarding challenges.",
    --     "confidence": 0.94,
    --     "sentiment": "neutral",
    --     "sentiment_score": 0.05,
    --     "words": [
    --       {"word": "Thanks", "start": 0, "end": 350, "confidence": 0.98},
    --       {"word": "for", "start": 360, "end": 480, "confidence": 0.99}
    --     ]
    --   },
    --   {
    --     "seq": 2,
    --     "speaker_label": "SPEAKER_01",
    --     "speaker_name": "Bob Chen",
    --     "start_ms": 13000,
    --     "end_ms": 28000,
    --     "text": "Absolutely. We've been struggling with onboarding for the past six months. Our current tool costs us about $200k a year.",
    --     "confidence": 0.91,
    --     "sentiment": "negative",
    --     "sentiment_score": -0.35
    --   }
    -- ]

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_transcripts_call ON transcripts(call_id);
CREATE INDEX idx_transcripts_org ON transcripts(org_id);
-- Full-text search on the concatenated transcript text
CREATE INDEX idx_transcripts_fts ON transcripts USING gin(to_tsvector('english', full_text));
-- GIN index on utterances for JSONB containment queries
CREATE INDEX idx_transcripts_utterances ON transcripts USING gin(utterances jsonb_path_ops);
```

### Transcript Search Query Examples

```sql
-- ============================================================
-- EXAMPLE: Full-text search across all transcripts
-- ============================================================

SELECT t.call_id, c.title, c.actual_start,
       ts_headline('english', t.full_text, plainto_tsquery('english', 'pricing objection'), 'MaxWords=30') AS snippet
FROM transcripts t
JOIN calls c ON c.id = t.call_id
WHERE t.org_id = '{{org_id}}'
  AND to_tsvector('english', t.full_text) @@ plainto_tsquery('english', 'pricing objection')
ORDER BY c.actual_start DESC
LIMIT 20;

-- ============================================================
-- EXAMPLE: Find all utterances by a specific speaker across calls
-- ============================================================

SELECT c.id AS call_id, c.title, u.value->>'text' AS text,
       (u.value->>'start_ms')::INT AS start_ms
FROM transcripts t
JOIN calls c ON c.id = t.call_id,
     jsonb_array_elements(t.utterances) AS u(value)
WHERE t.org_id = '{{org_id}}'
  AND u.value->>'speaker_name' = 'Bob Chen'
ORDER BY c.actual_start DESC, (u.value->>'seq')::INT;

-- ============================================================
-- EXAMPLE: Find calls where a specific company was mentioned
-- ============================================================

SELECT c.id, c.title, c.actual_start
FROM calls c
WHERE c.org_id = '{{org_id}}'
  AND c.participants @> '[{"company": "Prospect Corp"}]'::JSONB;
```

## AI Analysis

```sql
-- ============================================================
-- AI ANALYSIS (Single table with JSONB analysis results)
-- ============================================================

CREATE TABLE call_analysis (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE UNIQUE,
    org_id          UUID NOT NULL,
    llm_model       VARCHAR(50) NOT NULL,
    llm_prompt_version VARCHAR(20),
    analyzed_at     TIMESTAMPTZ NOT NULL DEFAULT now(),

    -- JSONB: AI-generated summary
    summary         JSONB NOT NULL DEFAULT '{}'::JSONB,
    -- Example summary JSONB:
    -- {
    --   "text": "Discovery call with Prospect Corp VP Engineering...",
    --   "key_topics": ["onboarding challenges", "pricing", "competitor comparison"],
    --   "decisions": ["Will schedule a technical deep-dive next week"],
    --   "action_items": ["Send ROI calculator", "Schedule demo with CTO"],
    --   "next_steps": ["Technical deep-dive Tuesday 3pm", "Send case study"]
    -- }

    -- JSONB: Talk pattern analytics
    analytics       JSONB NOT NULL DEFAULT '{}'::JSONB,
    -- Example analytics JSONB:
    -- {
    --   "longest_monologue_seconds": 95,
    --   "question_count": {"internal": 12, "external": 8},
    --   "filler_word_count": 7,
    --   "patience_score": 0.82,
    --   "energy_score": 0.75,
    --   "interactivity_score": 0.88,
    --   "talk_ratios": {"SPEAKER_00": 0.35, "SPEAKER_01": 0.45, "SPEAKER_02": 0.20},
    --   "next_step_clarity_score": 0.90
    -- }

    -- JSONB: Detected entities
    entities        JSONB NOT NULL DEFAULT '[]'::JSONB,
    -- Example entities JSONB:
    -- [
    --   {"type": "person", "text": "Sarah Johnson", "start_ms": 45000, "end_ms": 46200, "confidence": 0.92},
    --   {"type": "organization", "text": "Gong", "start_ms": 120000, "end_ms": 120800, "confidence": 0.98},
    --   {"type": "money", "text": "$200,000 per year", "start_ms": 28000, "end_ms": 29500, "confidence": 0.85},
    --   {"type": "competitor", "text": "Gong", "start_ms": 120000, "end_ms": 120800, "confidence": 0.98}
    -- ]

    -- JSONB: Topic classification (IAB Taxonomy aligned)
    topics          JSONB NOT NULL DEFAULT '[]'::JSONB,
    -- Example topics JSONB:
    -- [
    --   {"label": "Business/Sales", "confidence": 0.95},
    --   {"label": "Technology/Software", "confidence": 0.82}
    -- ]

    -- JSONB: Tracker matches
    tracker_matches JSONB NOT NULL DEFAULT '[]'::JSONB,
    -- Example tracker_matches JSONB:
    -- [
    --   {"tracker_id": "uuid", "tracker_name": "Competitor: Gong", "category": "competitor",
    --    "matches": [{"text": "We're also evaluating Gong", "start_ms": 120000, "end_ms": 122000}]},
    --   {"tracker_id": "uuid", "tracker_name": "Objection: Pricing", "category": "objection",
    --    "matches": [{"text": "that seems expensive compared to", "start_ms": 340000, "end_ms": 343000}]}
    -- ]

    -- JSONB: Sentiment timeline
    sentiment_timeline JSONB NOT NULL DEFAULT '[]'::JSONB,
    -- Example sentiment_timeline JSONB:
    -- [
    --   {"minute": 0, "avg_sentiment": 0.1, "speaker_sentiments": {"SPEAKER_00": 0.2, "SPEAKER_01": 0.0}},
    --   {"minute": 5, "avg_sentiment": -0.2, "speaker_sentiments": {"SPEAKER_00": -0.1, "SPEAKER_01": -0.3}},
    --   {"minute": 10, "avg_sentiment": 0.4, "speaker_sentiments": {"SPEAKER_00": 0.5, "SPEAKER_01": 0.3}}
    -- ]

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_analysis_call ON call_analysis(call_id);
CREATE INDEX idx_analysis_org ON call_analysis(org_id);
CREATE INDEX idx_analysis_entities ON call_analysis USING gin(entities jsonb_path_ops);
CREATE INDEX idx_analysis_trackers ON call_analysis USING gin(tracker_matches jsonb_path_ops);
```

## Deals & CRM Sync

```sql
-- ============================================================
-- DEALS (Relational core + JSONB for custom fields and contacts)
-- ============================================================

CREATE TABLE deals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(500) NOT NULL,
    crm_provider    VARCHAR(20),
    crm_object_id   VARCHAR(255),
    stage           VARCHAR(100),
    amount          DECIMAL(15,2),
    currency_code   VARCHAR(3) DEFAULT 'USD',
    close_date      DATE,
    probability     DECIMAL(5,2),
    outcome         VARCHAR(20),
    loss_reason     VARCHAR(255),
    owner_id        UUID REFERENCES users(id) ON DELETE SET NULL,
    account_name    VARCHAR(255),

    -- JSONB: Deal contacts with roles
    contacts        JSONB NOT NULL DEFAULT '[]'::JSONB,
    -- Example contacts JSONB:
    -- [
    --   {"name": "Bob Chen", "email": "bob@prospect.com", "title": "VP Engineering",
    --    "role": "champion", "crm_contact_id": "003ABC123"},
    --   {"name": "Diana Lee", "email": "diana@prospect.com", "title": "CTO",
    --    "role": "economic_buyer", "crm_contact_id": "003ABC456"}
    -- ]

    -- JSONB: Custom deal fields defined by the organization
    custom_fields   JSONB NOT NULL DEFAULT '{}'::JSONB,
    -- Example custom_fields JSONB:
    -- {
    --   "competitor": "Gong",
    --   "use_case": "New business",
    --   "team_size": 45,
    --   "deployment_model": "cloud"
    -- }

    -- JSONB: Latest risk assessment snapshot
    risk_snapshot   JSONB NOT NULL DEFAULT '{}'::JSONB,
    -- Example risk_snapshot JSONB:
    -- {
    --   "active_signals": [
    --     {"type": "single_threaded", "severity": "high", "description": "Only one contact engaged", "detected_at": "2026-05-10T14:00:00Z"},
    --     {"type": "engagement_drop", "severity": "medium", "description": "No calls in 14 days", "detected_at": "2026-05-11T09:00:00Z"}
    --   ],
    --   "health_score": 62,
    --   "conversation_score": 70,
    --   "engagement_score": 45,
    --   "methodology_score": 72,
    --   "scored_at": "2026-05-12T00:00:00Z"
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_deals_org ON deals(org_id);
CREATE INDEX idx_deals_owner ON deals(owner_id);
CREATE INDEX idx_deals_crm ON deals(crm_provider, crm_object_id);
CREATE INDEX idx_deals_stage ON deals(stage);
CREATE INDEX idx_deals_outcome ON deals(outcome);
CREATE INDEX idx_deals_contacts ON deals USING gin(contacts jsonb_path_ops);
CREATE INDEX idx_deals_risk ON deals USING gin(risk_snapshot jsonb_path_ops);

-- Many-to-many: calls ↔ deals
CREATE TABLE call_deals (
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE,
    deal_id         UUID NOT NULL REFERENCES deals(id) ON DELETE CASCADE,
    association_source VARCHAR(20) NOT NULL DEFAULT 'auto',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (call_id, deal_id)
);

-- CRM sync log (relational — every sync is a distinct event)
CREATE TABLE crm_sync_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    integration_id  UUID NOT NULL REFERENCES integrations(id) ON DELETE CASCADE,
    call_id         UUID REFERENCES calls(id) ON DELETE SET NULL,
    deal_id         UUID REFERENCES deals(id) ON DELETE SET NULL,
    sync_direction  VARCHAR(10) NOT NULL,
    object_type     VARCHAR(50) NOT NULL,
    crm_object_id   VARCHAR(255),
    status          VARCHAR(20) NOT NULL,
    error_message   TEXT,
    payload_snapshot JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sync_log_integration ON crm_sync_log(integration_id);
CREATE INDEX idx_sync_log_status ON crm_sync_log(status);
```

## Methodology Scoring (Framework-Agnostic)

```sql
-- ============================================================
-- METHODOLOGY SCORING (Single table, all frameworks via JSONB)
-- ============================================================

CREATE TABLE methodology_scores (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE,
    deal_id         UUID NOT NULL REFERENCES deals(id) ON DELETE CASCADE,
    org_id          UUID NOT NULL,
    framework       VARCHAR(50) NOT NULL,    -- 'meddic', 'meddpicc', 'bant', 'spiced', 'custom:MEDDICC+'
    overall_score   INT NOT NULL CHECK (overall_score BETWEEN 0 AND 100),

    -- JSONB: Framework-specific scores and evidence
    scores          JSONB NOT NULL,
    -- Example scores JSONB for MEDDIC:
    -- {
    --   "metrics":           {"score": 85, "evidence": "Customer mentioned 30% reduction in onboarding time..."},
    --   "economic_buyer":    {"score": 60, "evidence": "VP Sales referenced but not yet on a call..."},
    --   "decision_criteria": {"score": 75, "evidence": "Listed three evaluation criteria: price, ease of use, integrations"},
    --   "decision_process":  {"score": 40, "evidence": "Said 'we have a process' but didn't describe steps"},
    --   "identify_pain":     {"score": 90, "evidence": "Described $200k/yr cost and 6-month onboarding struggle"},
    --   "champion":          {"score": 70, "evidence": "Sarah has been actively pushing internally"}
    -- }
    --
    -- Example scores JSONB for BANT:
    -- {
    --   "budget":    {"score": 90, "evidence": "Confirmed $50k annual budget available"},
    --   "authority": {"score": 70, "evidence": "Bob can recommend but Diana makes final call"},
    --   "need":      {"score": 85, "evidence": "Clear pain around onboarding speed"},
    --   "timeline":  {"score": 60, "evidence": "Wants to decide by Q3 but no hard deadline"}
    -- }
    --
    -- Example scores JSONB for a custom framework:
    -- {
    --   "custom_field_1": {"score": 80, "evidence": "..."},
    --   "custom_field_2": {"score": 65, "evidence": "..."}
    -- }

    llm_model       VARCHAR(50),
    llm_prompt_version VARCHAR(20),
    scored_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_methodology_call ON methodology_scores(call_id);
CREATE INDEX idx_methodology_deal ON methodology_scores(deal_id);
CREATE INDEX idx_methodology_org ON methodology_scores(org_id);
CREATE INDEX idx_methodology_framework ON methodology_scores(framework);
CREATE INDEX idx_methodology_scores ON methodology_scores USING gin(scores jsonb_path_ops);
```

### Methodology Query Examples

```sql
-- ============================================================
-- EXAMPLE: Latest MEDDIC score for a deal
-- ============================================================

SELECT overall_score, scores, scored_at
FROM methodology_scores
WHERE deal_id = '{{deal_id}}' AND framework = 'meddic'
ORDER BY scored_at DESC
LIMIT 1;

-- ============================================================
-- EXAMPLE: Average champion score across all deals for a rep
-- ============================================================

SELECT
    AVG((ms.scores->'champion'->>'score')::INT) AS avg_champion_score,
    COUNT(*) AS deals_scored
FROM methodology_scores ms
JOIN deals d ON d.id = ms.deal_id
WHERE d.owner_id = '{{user_id}}'
  AND ms.framework = 'meddic'
  AND ms.scored_at = (
      SELECT MAX(scored_at) FROM methodology_scores ms2
      WHERE ms2.deal_id = ms.deal_id AND ms2.framework = 'meddic'
  );

-- ============================================================
-- EXAMPLE: Deals with weak economic_buyer identification
-- ============================================================

SELECT d.name, d.stage, d.amount,
       (ms.scores->'economic_buyer'->>'score')::INT AS eb_score,
       ms.scores->'economic_buyer'->>'evidence' AS eb_evidence
FROM methodology_scores ms
JOIN deals d ON d.id = ms.deal_id
WHERE ms.org_id = '{{org_id}}'
  AND ms.framework = 'meddic'
  AND (ms.scores->'economic_buyer'->>'score')::INT < 50
  AND ms.scored_at = (
      SELECT MAX(scored_at) FROM methodology_scores ms2
      WHERE ms2.deal_id = ms.deal_id AND ms2.framework = 'meddic'
  )
ORDER BY d.amount DESC;
```

## Coaching

```sql
-- ============================================================
-- COACHING (Relational + JSONB for flexible scoring criteria)
-- ============================================================

CREATE TABLE coaching_scorecards (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    calls_analyzed  INT NOT NULL DEFAULT 0,

    -- JSONB: Flexible scoring dimensions (varies per org's coaching criteria)
    metrics         JSONB NOT NULL DEFAULT '{}'::JSONB,
    -- Example metrics JSONB:
    -- {
    --   "talk_ratio": {"avg": 0.38, "trend": "improving", "benchmark": 0.40},
    --   "question_rate": {"avg": 2.3, "trend": "stable", "benchmark": 2.0},
    --   "monologue_avg_seconds": {"avg": 45, "trend": "improving", "benchmark": 60},
    --   "patience_score": {"avg": 0.82, "trend": "stable", "benchmark": 0.75},
    --   "next_step_clarity": {"avg": 0.88, "trend": "improving", "benchmark": 0.80},
    --   "methodology_adherence_pct": 85,
    --   "custom_criteria": {
    --     "discovery_depth": {"score": 78, "trend": "improving"},
    --     "objection_handling": {"score": 65, "trend": "declining"}
    --   }
    -- }

    manager_notes   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_scorecards_user ON coaching_scorecards(user_id);
CREATE INDEX idx_scorecards_period ON coaching_scorecards(period_start, period_end);

CREATE TABLE coaching_moments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    call_id         UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE,
    org_id          UUID NOT NULL,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    moment_type     VARCHAR(50) NOT NULL,
    severity        VARCHAR(10) NOT NULL DEFAULT 'info',
    start_ms        INT NOT NULL,
    end_ms          INT NOT NULL,
    description     TEXT NOT NULL,
    suggestion      TEXT,
    reviewed_by     UUID REFERENCES users(id),
    reviewed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_moments_call ON coaching_moments(call_id);
CREATE INDEX idx_moments_user ON coaching_moments(user_id);
CREATE INDEX idx_moments_type ON coaching_moments(moment_type);
```

## Trackers

```sql
-- ============================================================
-- TRACKERS (Relational — stable structure)
-- ============================================================

CREATE TABLE trackers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    category        VARCHAR(50) NOT NULL,
    keywords        TEXT[] NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_trackers_org ON trackers(org_id);
```

## Notifications

```sql
-- ============================================================
-- NOTIFICATIONS
-- ============================================================

CREATE TABLE notifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    notification_type VARCHAR(50) NOT NULL,
    title           VARCHAR(255) NOT NULL,
    body            TEXT,
    reference_type  VARCHAR(30),
    reference_id    UUID,
    is_read         BOOLEAN NOT NULL DEFAULT false,
    -- JSONB for delivery tracking across channels
    delivery        JSONB NOT NULL DEFAULT '{}'::JSONB,
    -- Example delivery JSONB:
    -- {
    --   "in_app": {"delivered_at": "2026-05-12T10:30:00Z"},
    --   "email": {"delivered_at": "2026-05-12T10:30:05Z", "message_id": "abc123"},
    --   "slack": {"delivered_at": "2026-05-12T10:30:02Z", "channel": "#deals", "ts": "1234567890.123456"}
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_notifications_user ON notifications(user_id);
CREATE INDEX idx_notifications_unread ON notifications(user_id) WHERE is_read = false;
```

## Audit Log

```sql
-- ============================================================
-- AUDIT LOG (Lightweight event trail without full event sourcing)
-- ============================================================

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    actor_id        UUID,
    actor_type      VARCHAR(20) NOT NULL DEFAULT 'user',
    action          VARCHAR(100) NOT NULL,    -- 'call.created', 'deal.stage_changed', 'crm.sync_pushed'
    resource_type   VARCHAR(50) NOT NULL,     -- 'call', 'deal', 'user', 'integration'
    resource_id     UUID NOT NULL,
    changes         JSONB,                    -- {field: {old: X, new: Y}} for state changes
    metadata        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_org ON audit_log(org_id);
CREATE INDEX idx_audit_resource ON audit_log(resource_type, resource_id);
CREATE INDEX idx_audit_action ON audit_log(action);
CREATE INDEX idx_audit_created ON audit_log(created_at);

-- Partition by month for manageability
-- CREATE TABLE audit_log_2026_05 PARTITION OF audit_log FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');
```

## Row-Level Security

```sql
-- ============================================================
-- ROW-LEVEL SECURITY
-- ============================================================

ALTER TABLE calls ENABLE ROW LEVEL SECURITY;
ALTER TABLE deals ENABLE ROW LEVEL SECURITY;
ALTER TABLE transcripts ENABLE ROW LEVEL SECURITY;
ALTER TABLE methodology_scores ENABLE ROW LEVEL SECURITY;
ALTER TABLE call_analysis ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation_calls ON calls
    USING (org_id = current_setting('app.current_org_id')::UUID);

CREATE POLICY tenant_isolation_deals ON deals
    USING (org_id = current_setting('app.current_org_id')::UUID);

CREATE POLICY tenant_isolation_transcripts ON transcripts
    USING (org_id = current_setting('app.current_org_id')::UUID);

CREATE POLICY tenant_isolation_methodology ON methodology_scores
    USING (org_id = current_setting('app.current_org_id')::UUID);

CREATE POLICY tenant_isolation_analysis ON call_analysis
    USING (org_id = current_setting('app.current_org_id')::UUID);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organization & Users | 3 | organizations, users, teams |
| Integrations | 1 | integrations (credentials in JSONB) |
| Calls | 1 | calls (participants, consent, recording all in JSONB) |
| Transcripts | 1 | transcripts (utterances in JSONB array) |
| AI Analysis | 1 | call_analysis (summary, analytics, entities, trackers, sentiment all in JSONB) |
| Deals & CRM | 3 | deals, call_deals, crm_sync_log |
| Methodology | 1 | methodology_scores (all frameworks via JSONB) |
| Coaching | 2 | coaching_scorecards, coaching_moments |
| Trackers | 1 | trackers |
| Notifications | 1 | notifications |
| Audit | 1 | audit_log |
| **Total** | **16** | ~50% fewer tables than the normalized model |

---

## Key Design Decisions

1. **Participants embedded in the `calls` row as JSONB, not a separate table.** A typical call has 2-6 participants. Embedding them avoids a JOIN on every call query and keeps participant data co-located with the call. The trade-off is that querying "all calls where Bob Chen participated" requires a JSONB containment query (`@>`) rather than a simple foreign key lookup — but the GIN index makes this performant.

2. **Single `methodology_scores` table for all frameworks.** The `framework` column discriminates between MEDDIC, BANT, SPICED, and custom frameworks. The `scores` JSONB holds framework-specific fields. Adding a new methodology framework — including customer-defined custom frameworks stored in `organizations.settings.custom_methodologies` — requires zero DDL changes. The trade-off is that aggregate queries across methodology fields require JSONB operators (`->>`, `->`) rather than direct column references.

3. **Transcript utterances stored as a JSONB array, not separate rows.** A 30-minute call produces ~200-500 utterances. Storing them as a JSONB array in the `transcripts` row keeps the entire transcript in one row, simplifies retrieval (one SELECT, no JOIN), and matches the format returned by ASR providers (AssemblyAI, Deepgram). Full-text search uses the `full_text` column (concatenated text). The trade-off is that updating a single utterance requires rewriting the entire JSONB array.

4. **`call_analysis` is a single row per call with multiple JSONB columns.** Rather than separate tables for summaries, analytics, entities, trackers, and sentiment, all analysis results live in one row. This matches how AI analysis is generated (one LLM call produces all outputs) and how it's consumed (the call detail page loads everything at once). Adding a new analysis type (e.g., `competitive_positioning`) just means adding a new JSONB column — no migration of existing data needed.

5. **`deals.risk_snapshot` is a mutable snapshot, not an append-only history.** Unlike the event-sourced model where every risk assessment is preserved, this model stores only the latest risk snapshot on the deal. Historical risk data is available in the `audit_log` table for compliance, but the primary query path ("show me all high-risk deals") hits the snapshot directly. This trades temporal depth for query simplicity.

6. **Custom deal fields via `deals.custom_fields` JSONB.** Organizations can define custom fields (competitor, use case, team size) in `organizations.settings.custom_deal_fields`. Values are stored in `deals.custom_fields`. This enables customer-specific deal attributes without per-tenant schema changes — critical for a multi-tenant SaaS product.

7. **Lightweight audit log instead of full event sourcing.** The `audit_log` table records state changes with `{old, new}` diffs in JSONB, providing sufficient audit trail for SOC 2 and GDPR compliance without the architectural complexity of a full event-sourced system. The trade-off is that temporal reconstruction ("what was the deal state on March 15?") requires scanning the audit log and applying changes, rather than simply replaying events.

8. **Consent embedded in calls, not a separate table.** Recording consent is logically part of the call lifecycle. Embedding it in `calls.consent_status` JSONB keeps consent data co-located with the call it governs, simplifying compliance queries ("show all calls where consent was not obtained"). The GIN index enables efficient querying.
