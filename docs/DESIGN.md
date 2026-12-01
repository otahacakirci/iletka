# iletka — Design Doc v0.1

## 1. Scope

### 1.1 In scope (v0.1)

* **Endpoint Registration (F1):** Subscription CRUD operations.
  * Aligning with the `App → Endpoint` hierarchy.
  * Maximum 3 endpoints per application to limit worst-case latency during synchronous delivery.
* **Event Types & Filtering (F2):** Simple string-based filtering (`^[a-zA-Z0-9\-_.]+$`, max 256 chars). An empty filter list receives all events. No JSONSchema validation.
* **Payload Format & Event ID (F3):**
  * The payload is stored exactly as received (raw text, not JSONB) to ensure byte-for-byte equality for HMAC calculation in v0.3.
  * The server generates a UUIDv7 chronological ID prefixed with `msg_` (using the `uuid-creator` library).
* **Synchronous Delivery & Timeout (F5):**
  * Sequential HTTP delivery.
  * 2 seconds connect timeout, 5 seconds read timeout.
  * HTTP calls must be made outside the database transaction to prevent connection pool exhaustion.
  * Redirects are explicitly disabled in the HTTP client to mitigate Blind SSRF.
* **Delivery Logs (F8):**
  * Deliveries (`delivery`) and attempts (`delivery_attempt`) are stored in separate tables.
  * The response body read is truncated at 4 KB to protect memory.
* **Security & Allowlist (F12):**
  * Strict URL allowlisting. Endpoints must match an allowed host list provided via environment variable.
  * The allowlist must explicitly permit our own internal demo receivers (even if they reside on private IPs/Docker networks).
  * The SSRF validation must happen **at delivery time** (during DNS resolution) to prevent DNS rebinding attacks, not just at registration.

### 1.2 Out of scope (later versions)

* **Signing & Replay Protection (F4):** Deferred to v0.3. Requires holistic design. README will state: "v0.1 deliveries are unsigned."
* **Retries & Asynchronous Dispatch (F6):** Deferred to v0.2. `Retry-After` headers are ignored.
* **Manual Redelivery (F7):** Deferred to v0.2.
* **Automatic Endpoint Disabling (F9):** Deferred to v0.3 (circuit breaker). Manual toggling is supported.
* **Ordering Guarantees (F10):** Deferred to v0.5 (explicitly documented as non-guaranteed).
* **Secret Rotation (F11):** Deferred to later versions.

## 2. Actors & User Stories

### 2.1 Event-Sending Developer
*Integrates `iletka` into their own backend to dispatch webhooks reliably and debug delivery failures.*

1. **Register and filter an endpoint**
   * *As an event-sending developer, I want to register a subscriber URL with optional event-type filters under my application, so that I can start routing domain events to that endpoint within 5 minutes.*
   * **Acceptance criteria:**
     * `POST /api/v1/apps/{appId}/endpoints` with a valid allowlisted URL and `eventTypes` matching `^[a-zA-Z0-9\-_.]+$` (max 256 chars) returns `201 Created` containing the generated endpoint `id`.
     * Exceeding 3 endpoints for the app, providing an invalid URL, or targeting a disallowed host returns `422 Unprocessable Entity` with an RFC 9457 `application/problem+json` body.

2. **Publish an event and get a trackable ID**
   * *As an event-sending developer, I want to publish a raw JSON event with an `X-Event-Type` header and immediately receive a server-generated message ID, so that I can correlate my application logs with outgoing webhook deliveries without payload re-serialization.*
   * **Acceptance criteria:**
     * `POST /api/v1/apps/{appId}/messages` with `Content-Type: application/json`, a valid `X-Event-Type` header (`^[a-zA-Z0-9\-_.]+$`, max 256 chars), and valid JSON body (≤ 256 KB) returns `202 Accepted` containing `id` (`msg_<uuidv7>`).
     * Missing/invalid `X-Event-Type` or invalid JSON returns `400`, payloads > 256 KB return `413`, and non-JSON `Content-Type` returns `415`, each as `application/problem+json`.

3. **Inspect delivery status and failure details**
   * *As an event-sending developer, I want to query the delivery log and attempt details for a published message, so that I can verify whether each subscriber succeeded, failed, or was skipped.*
   * **Acceptance criteria:**
     * `GET /api/v1/apps/{appId}/messages/{messageId}/deliveries` returns `200 OK` with each delivery's `status` (`SUCCEEDED`, `FAILED`, or `SKIPPED`) and `attempts` (HTTP status code and failure reason; see OQ-6 regarding `responseBody` exposure).
     * Querying a non-existent `appId` or `messageId` returns `404 Not Found` (`application/problem+json`).

4. **Manually pause a broken endpoint**
   * *As an event-sending developer, I want to manually disable an endpoint without deleting it, so that I can stop sending traffic to a failing subscriber while keeping its configuration and audit trail.*
   * **Acceptance criteria:**
     * `PATCH /api/v1/apps/{appId}/endpoints/{endpointId}` with `{"disabled": true}` returns `200 OK`.
     * Subsequent matching messages record a delivery with status `SKIPPED` and create **no** `delivery_attempt` row.

5. **Manually redeliver a failed message `(v0.2)`**
   * *As an event-sending developer, I want to trigger a manual redelivery for a failed delivery after the subscriber recovers, so that I do not have to re-emit the event from my application.*
   * **Acceptance criteria:**
     * Deferred to `(v0.2)` (not implemented in v0.1); will append a new `delivery_attempt` while preserving the original `webhook-id`.

### 2.2 Endpoint Owner (Subscriber)
*Operates the HTTP receiver that consumes webhook events dispatched by `iletka`.*

1. **Prepare for idempotent deduplication via `webhook-id`**
   * *As an endpoint owner, I want every incoming webhook request to include a stable `webhook-id` and `webhook-timestamp` header alongside the exact raw payload, so that my receiver is ready for idempotent deduplication when retries and redelivery arrive in v0.2.*
   * **Acceptance criteria:**
     * Every outgoing request includes `webhook-id` (`msg_<uuidv7>`), `webhook-timestamp` (Unix epoch seconds), and `User-Agent: iletka/0.1`, and delivers the ingested raw JSON payload byte-for-byte.
     * **Honest v0.1 limitation:** `iletka` does **not** retry or support manual redelivery in v0.1, so it never produces duplicate deliveries on its own. If the event sender posts the same event twice, each ingest generates a new `msg_` ID and `webhook-id` cannot deduplicate sender-side duplicates; sender-side idempotency keys and retries/redelivery (which reuse `webhook-id`) arrive in `(v0.2)`.

2. **Receive only subscribed event types**
   * *As an endpoint owner, I want to filter my subscription to specific `eventTypes` (or leave the list empty to receive all), so that my receiver is not flooded with unrelated events.*
   * **Acceptance criteria:**
     * An endpoint registered with `eventTypes: ["order.created"]` receives a `POST` for `order.created` and receives **no** HTTP request for `user.deleted`.
     * An endpoint registered with an empty `eventTypes` list (`[]`) receives every event published to its application.

3. **Rely on a predictable HTTP status and timeout contract**
   * *As an endpoint owner, I want clear rules on which HTTP statuses count as success and how long `iletka` waits, so that I can implement a compliant receiver handler.*
   * **Acceptance criteria:**
     * Only `2xx` responses mark a delivery `SUCCEEDED`; `3xx` (redirects are not followed), `4xx`, and `5xx` mark it `FAILED` after a single attempt in v0.1.
     * Connections timing out after 2 s or responses taking longer than 5 s are aborted and recorded as `FAILED` / `TIMEOUT`.

4. **Verify that incoming requests authentically come from `iletka` `(v0.3)`**
   * *As an endpoint owner, I want to verify an HMAC signature header on every incoming webhook, so that I can reject spoofed requests and replay attacks.*
   * **Acceptance criteria:**
     * **Honest v0.1 limitation:** v0.1 deliveries are **unsigned** (`README.md` states: *"v0.1 deliveries are unsigned"*). Endpoint owners **cannot** cryptographically verify request origin in v0.1 and must rely on network/allowlist isolation (`User-Agent: iletka/0.1` is informational only, not a security boundary).
     * Deferred to `(v0.3)`: outgoing requests will carry Standard Webhooks HMAC signature headers computed over the stored raw payload and `webhook-timestamp`.

### 2.3 Demo Visitor
*Evaluates `iletka` in a public demo environment (`ILETKA_DEMO_MODE=true`) with zero setup, bounded by strict fail-closed guardrails.*

1. **Send a test event and inspect outcomes in under 2 minutes**
   * *As a demo visitor, I want to send a sample event to the pre-seeded `app_demo` application without creating an account or configuring API keys, so that I can observe `SUCCEEDED`, `FAILED`, and `SKIPPED` deliveries against internal demo receivers within 2 minutes.*
   * **Acceptance criteria:**
     * When `ILETKA_DEMO_MODE=true`, `POST /api/v1/apps/app_demo/messages` with a valid `X-Event-Type` header succeeds without an `Authorization` header and returns `202 Accepted` with `id` (`msg_<uuidv7>`).
     * `GET /api/v1/apps/app_demo/messages/{messageId}/deliveries` returns `200 OK` listing each internal demo receiver's delivery status, HTTP status code, and failure reason; `responseBody` is **only** exposed for built-in internal demo receivers (never for non-demo hosts) to prevent full-read SSRF.

2. **Prevented from mutating shared demo state or creating arbitrary apps**
   * *As a demo visitor, I want mutation and app-creation endpoints to be forbidden without an API key, so that no visitor can delete or disable `app_demo`'s seeded endpoints or bypass the 3-endpoint cap by creating unlimited apps.*
   * **Acceptance criteria:**
     * Unauthenticated calls to `POST /api/v1/apps`, `POST/PATCH/DELETE /api/v1/apps/app_demo/endpoints/**`, or any non-`app_demo` path return `403 Forbidden` (`application/problem+json`).
     * Authenticated operators using `Authorization: Bearer <ILETKA_API_KEY>` retain full access to manage apps and endpoints.

3. **Bounded by payload and content-type limits on the shared demo**
   * *As a demo visitor, I want clear error responses when I send oversized or malformed payloads to `app_demo`, so that one visitor cannot exhaust resources on the shared demo.*
   * **Acceptance criteria:**
     * Sending a payload > 256 KB to `POST /api/v1/apps/app_demo/messages` returns `413 Payload Too Large` (`application/problem+json`).
     * Sending a non-JSON `Content-Type` returns `415`, and invalid JSON or a missing/invalid `X-Event-Type` header returns `400` (`application/problem+json`).

## 3. Domain Model

Five core entities model the `Application → Endpoint` subscription hierarchy and the `Message → Delivery → DeliveryAttempt` dispatch lifecycle. All IDs are prefixed chronological UUIDv7 strings (`app_`, `ep_`, `msg_`, `del_`, `att_`) except the pre-seeded `app_demo`.

```mermaid
erDiagram
    APPLICATION ||--o{ ENDPOINT : "owns (0..3 active)"
    APPLICATION ||--o{ MESSAGE : "ingests (0..*)"
    MESSAGE ||--o{ DELIVERY : "fans out to (0..*)"
    ENDPOINT ||--o{ DELIVERY : "targets (0..*)"
    DELIVERY ||--o{ DELIVERY_ATTEMPT : "records (0..*)"

    APPLICATION {
        text id PK "app_<uuidv7> or app_demo"
        text name "NOT NULL"
        timestamptz created_at "NOT NULL, immutable"
    }

    ENDPOINT {
        text id PK "ep_<uuidv7>"
        text application_id FK "NOT NULL, immutable"
        text url "NOT NULL"
        text_array filter_types "NOT NULL, default '{}'"
        boolean disabled "NOT NULL, default false"
        boolean is_demo_receiver "NOT NULL, default false"
        timestamptz created_at "NOT NULL, immutable"
        timestamptz updated_at "NOT NULL"
        timestamptz deleted_at "NULL (soft delete)"
    }

    MESSAGE {
        text id PK "msg_<uuidv7>"
        text application_id FK "NOT NULL, immutable"
        text event_type "NOT NULL, immutable"
        text payload "NOT NULL, raw JSON text, immutable"
        timestamptz created_at "NOT NULL, immutable"
    }

    DELIVERY {
        text id PK "del_<uuidv7>"
        text message_id FK "NOT NULL, immutable"
        text endpoint_id FK "NOT NULL, immutable"
        text status "NOT NULL (PENDING|SUCCEEDED|FAILED|SKIPPED)"
        timestamptz created_at "NOT NULL, immutable"
        timestamptz updated_at "NOT NULL"
    }

    DELIVERY_ATTEMPT {
        text id PK "att_<uuidv7>"
        text delivery_id FK "NOT NULL, immutable"
        smallint attempt_number "NOT NULL, >= 1, immutable"
        text target_url "NOT NULL, URL snapshot at attempt time, immutable"
        smallint http_status "NULL if network/timeout error, immutable"
        text error_code "NULL on 2xx (TIMEOUT|REDIRECT|HTTP_ERROR|NETWORK_ERROR|SSRF_BLOCKED), immutable"
        text response_body "NULL, truncated <= 4 KB, immutable"
        integer duration_ms "NOT NULL, >= 0, immutable"
        timestamptz attempted_at "NOT NULL, immutable"
    }
```

### 3.1 Entity Definitions & Immutability

| Entity | Column | PostgreSQL Type | Nullable | Mutable after insert? | Notes |
|---|---|---|---|---|---|
| **`application`** | `id` | `TEXT` (PK) | No | No | `app_<uuidv7>` (or `app_demo` in demo mode). |
| | `name` | `VARCHAR(128)` | No | Yes | Human-readable application name. |
| | `created_at` | `TIMESTAMPTZ` | No | No | Server UTC timestamp (`DEFAULT now()`). |
| **`endpoint`** | `id` | `TEXT` (PK) | No | No | `ep_<uuidv7>`. |
| | `application_id` | `TEXT` (FK → `application.id`) | No | No | Parent app; locked with `SELECT ... FOR UPDATE` on insert to enforce 3-endpoint cap. |
| | `url` | `TEXT` | No | Yes (`PATCH`) | Target HTTPS/HTTP URL (allowlist-validated). |
| | `filter_types` | `TEXT[]` | No | Yes (`PATCH`) | `DEFAULT '{}'`. Empty array subscribes to all event types. |
| | `disabled` | `BOOLEAN` | No | Yes (`PATCH`) | `DEFAULT false`. When `true`, matching deliveries become `SKIPPED`. |
| | `is_demo_receiver` | `BOOLEAN` | No | No | `DEFAULT false`. `true` only for seeded internal demo receivers (gates `responseBody` exposure in demo mode). |
| | `created_at` | `TIMESTAMPTZ` | No | No | Creation timestamp. |
| | `updated_at` | `TIMESTAMPTZ` | No | Yes | Updated on `PATCH` or soft delete. |
| | `deleted_at` | `TIMESTAMPTZ` | Yes | Yes (`DELETE`) | `NULL` while active; set on soft delete (OQ-5). |
| **`message`** | `id` | `TEXT` (PK) | No | **Entire row immutable** | `msg_<uuidv7>`; sent as `webhook-id` header. |
| | `application_id` | `TEXT` (FK → `application.id`) | No | No | Owning application. |
| | `event_type` | `VARCHAR(256)` | No | No | Validated against `^[a-zA-Z0-9\-_.]+$` from `X-Event-Type`. |
| | `payload` | `TEXT` | No | No | Raw UTF-8 JSON stored byte-for-byte (not `JSONB`) for v0.3 HMAC signing; ≤ 256 KB. |
| | `created_at` | `TIMESTAMPTZ` | No | No | Ingest timestamp. |
| **`delivery`** | `id` | `TEXT` (PK) | No | No | `del_<uuidv7>`. |
| | `message_id` | `TEXT` (FK → `message.id`) | No | No | Source message. |
| | `endpoint_id` | `TEXT` (FK → `endpoint.id`) | No | No | Target endpoint. |
| | `status` | `VARCHAR(16)` | No | Yes | `CHECK (status IN ('PENDING','SUCCEEDED','FAILED','SKIPPED'))`. Transitions only from `PENDING` in v0.1. |
| | `created_at` | `TIMESTAMPTZ` | No | No | Fan-out creation timestamp. |
| | `updated_at` | `TIMESTAMPTZ` | No | Yes | Updated when status transitions out of `PENDING`. |
| **`delivery_attempt`** | `id` | `TEXT` (PK) | No | **Entire row immutable** | `att_<uuidv7>`. Append-only audit log. |
| | `delivery_id` | `TEXT` (FK → `delivery.id`) | No | No | Parent delivery. |
| | `attempt_number` | `SMALLINT` | No | No | `CHECK (attempt_number >= 1)`. Always `1` in v0.1; increments in v0.2 retries/redelivery. |
| | `target_url` | `TEXT` | No | No | Immutable snapshot of `endpoint.url` used for this attempt (preserves audit accuracy if the endpoint URL is later updated via `PATCH`). |
| | `http_status` | `SMALLINT` | Yes | No | Response HTTP status code (`NULL` if connection failed, timed out, or blocked by SSRF check). |
| | `error_code` | `VARCHAR(32)` | Yes | No | `NULL` on `2xx`; otherwise `TIMEOUT`, `REDIRECT`, `HTTP_ERROR`, `NETWORK_ERROR`, or `SSRF_BLOCKED`. |
| | `response_body` | `TEXT` | Yes | No | First ≤ 4 KB of subscriber response body (`NULL` if no response received). |
| | `duration_ms` | `INTEGER` | No | No | `CHECK (duration_ms >= 0)`. End-to-end attempt latency in milliseconds. |
| | `attempted_at` | `TIMESTAMPTZ` | No | No | Timestamp when the HTTP request was initiated (matches `webhook-timestamp`). |

### 3.2 Relationships, Cardinalities & Deletion Behavior (OQ-5 Decision)

| Relationship | Cardinality | Foreign Key & `ON DELETE` | Rationale & Behavior |
|---|---|---|---|
| `application → endpoint` | `1 : 0..3` (active) | `endpoint.application_id` (`ON DELETE RESTRICT`) | Max 3 active (`deleted_at IS NULL`) endpoints per app, enforced transactionally via `SELECT ... FOR UPDATE` on `application`. |
| `application → message` | `1 : 0..*` | `message.application_id` (`ON DELETE RESTRICT`) | Applications with historical messages cannot be hard-deleted accidentally. |
| `message → delivery` | `1 : 0..*` | `delivery.message_id` (`ON DELETE RESTRICT`) | `0` deliveries if no active endpoint matches `event_type`; up to `3` in v0.1. Audit history is preserved. |
| `endpoint → delivery` | `1 : 0..*` | `delivery.endpoint_id` (`ON DELETE RESTRICT`) | **Soft delete on `endpoint` (OQ-5):** `DELETE /apps/{appId}/endpoints/{endpointId}` sets `deleted_at = now()` instead of removing the row. |
| `delivery → delivery_attempt` | `1 : 0..*` | `delivery_attempt.delivery_id` (`ON DELETE RESTRICT`) | `0` attempts when `PENDING` or `SKIPPED`; `1` in v0.1 when `SUCCEEDED`/`FAILED`; `1..N` in v0.2 with retries/redelivery. |

* **Why Soft Delete for Endpoints (OQ-5):**
  * Hard-deleting with `ON DELETE CASCADE` would wipe historical `delivery` and `delivery_attempt` logs (violating F8).
  * Hard-deleting with `ON DELETE SET NULL` would erase which endpoint a historical delivery targeted.
  * Soft-deleting (`deleted_at = now()`) preserves the full audit trail, immediately frees a slot under the 3-endpoint cap (`WHERE deleted_at IS NULL`), excludes the endpoint from future fan-outs, and safely handles any `PENDING` deliveries left by a crash (the v0.2 dispatcher checks `endpoint.deleted_at IS NOT NULL` and transitions them to `SKIPPED`).
  * Subsequent `GET`, `PATCH`, or `DELETE` calls against a soft-deleted endpoint return `404 Not Found`.
  * Nightly demo resets use `TRUNCATE application CASCADE` out-of-band.

### 3.3 Filter Types Storage Decision (`TEXT[]` vs Join Table)

* **Decision:** Store `filter_types` as a PostgreSQL array column (`TEXT[] NOT NULL DEFAULT '{}'`) directly on `endpoint`.
* **Rationale:**
  1. **Zero extra joins on the hot path:** Ingest fan-out loads all active endpoints for an app (`SELECT * FROM endpoint WHERE application_id = $1 AND deleted_at IS NULL` — at most 3 rows in v0.1). Keeping `filter_types` inline avoids a join or N+1 query on every message.
  2. **Clean empty-set semantics:** `'{}'` unambiguously means "receive all event types" without nullable columns or missing-row checks.
  3. **Atomic updates:** `PATCH /endpoints/{id}` replaces the filter list in a single-row `UPDATE` instead of diffing/deleting/inserting rows in a join table.
  4. **Future-proof indexing:** If a later version removes the 3-endpoint cap and needs DB-side filtering across thousands of endpoints, PostgreSQL supports a `GIN` index directly on `TEXT[]` (`filter_types @> ARRAY[$1]`) without a schema migration.

### 3.4 Uniqueness Constraints & Indexes

| Name | Table & Definition | Type | Rationale / Query Served |
|---|---|---|---|
| `idx_endpoint_app_active` | `endpoint (application_id) WHERE deleted_at IS NULL` | Partial B-tree | Serves active endpoint listing, 3-endpoint cap `COUNT(*)`, and message fan-out (`WHERE application_id = $1 AND deleted_at IS NULL`). |
| `uq_endpoint_app_url_active` | `endpoint (application_id, url) WHERE deleted_at IS NULL` | Partial Unique | Prevents registering the exact same URL twice on one app while still allowing re-registration after soft delete (duplicate → `422`). |
| `idx_message_app_created` | `message (application_id, created_at DESC)` | B-tree | Serves chronological message listing per app (`WHERE application_id = $1 ORDER BY created_at DESC LIMIT $2`) and app-scoped message lookups. |
| `uq_delivery_message_endpoint` | `delivery (message_id, endpoint_id)` | Unique | Enforces at most one delivery per `(message, endpoint)` pair; leading column `message_id` also serves `GET /apps/{appId}/messages/{messageId}/deliveries`. |
| `idx_delivery_endpoint_created` | `delivery (endpoint_id, created_at DESC)` | B-tree | Serves per-endpoint delivery history queries (`WHERE endpoint_id = $1 ORDER BY created_at DESC LIMIT $2`). |
| `idx_delivery_pending` | `delivery (created_at) WHERE status = 'PENDING'` | Partial B-tree | Serves crash recovery and v0.2 dispatcher polling (`WHERE status = 'PENDING' ORDER BY created_at ASC FOR UPDATE SKIP LOCKED`); stays near-empty once deliveries complete. |
| `uq_attempt_delivery_number` | `delivery_attempt (delivery_id, attempt_number)` | Unique | Guarantees unique sequential `attempt_number` per delivery; leading column `delivery_id` serves attempt hydration (`WHERE delivery_id = ANY($1) ORDER BY attempt_number ASC`). |

## 4. Delivery State Machine

Deliveries start in `PENDING` (when an active matching endpoint is enabled) or directly in `SKIPPED` (when the endpoint is manually disabled). State transitions occur outside the HTTP call's network I/O so database connections are never held open during subscriber calls.

```mermaid
stateDiagram-v2
    [*] --> PENDING : Ingest fan-out (endpoint enabled)
    [*] --> SKIPPED : Ingest fan-out (endpoint disabled)

    PENDING --> SUCCEEDED : HTTP 2xx received
    PENDING --> FAILED : Non-2xx / Timeout / Redirect / SSRF blocked
    PENDING --> SKIPPED : Endpoint disabled or deleted before dispatch (v0.2)
    FAILED --> PENDING : Manual redelivery requested (v0.2)

    SUCCEEDED --> [*]
    SKIPPED --> [*]
    FAILED --> [*] : Terminal in v0.1
```

### 4.1 State Transitions

| Source State | Event / Condition | Target State | Triggered By | Version |
|---|---|---|---|---|
| `[*]` (New) | Message ingested and matching active endpoint has `disabled = false` | `PENDING` | Ingest service (`POST /messages`) | `v0.1` |
| `[*]` (New) | Message ingested and matching active endpoint has `disabled = true` | `SKIPPED` | Ingest service (`POST /messages`) | `v0.1` |
| `PENDING` | Outgoing HTTP call returns `2xx` | `SUCCEEDED` | Sync dispatcher (`v0.1`) / Async worker (`v0.2`) | `v0.1` |
| `PENDING` | Outgoing HTTP call fails (`3xx`, `4xx`, `5xx`, `TIMEOUT`, `NETWORK_ERROR`, `SSRF_BLOCKED`) | `FAILED` | Sync dispatcher (`v0.1`) | `v0.1` |
| `PENDING` | Retry budget exhausted after non-`2xx` / transport failure | `FAILED` | Async worker (`v0.2`) | `(v0.2)` |
| `PENDING` | Endpoint found `disabled = true` or `deleted_at IS NOT NULL` at dispatch time | `SKIPPED` | Async worker (`v0.2`) | `(v0.2)` |
| `FAILED` | Operator triggers manual redelivery (`POST .../deliveries/{id}/redeliver`) | `PENDING` | Redelivery API (`v0.2`) | `(v0.2)` |

### 4.2 Design Decisions & Guardrails

* **Why `SKIPPED` is created directly (not `PENDING → SKIPPED`) in v0.1:**
  * At ingest fan-out time, if `endpoint.disabled == true`, the `delivery` row is inserted directly with `status = 'SKIPPED'` and **no** `delivery_attempt` row is created.
  * Direct creation avoids polling/contaminating the `idx_delivery_pending` partial index, skips a pointless `INSERT (PENDING)` + `UPDATE (SKIPPED)` round-trip, and guarantees a crash right after commit never leaves a disabled endpoint's delivery stranded in `PENDING`.
  * The `PENDING → SKIPPED` transition only applies in `(v0.2)` when an endpoint is disabled or soft-deleted *between* async ingest commit and worker dequeue.
* **Terminal States:**
  * In **v0.1**, `SUCCEEDED`, `SKIPPED`, and `FAILED` are all **terminal** — once a delivery leaves `PENDING`, it never transitions again.
  * In **(v0.2)**, `SUCCEEDED` and `SKIPPED` remain permanently terminal; only `FAILED` can be re-opened to `PENDING` via explicit manual redelivery.
* **Forbidden Transitions & Enforcement in Code:**
  * **Forbidden in v0.1:** Any transition out of `SUCCEEDED`, `SKIPPED`, or `FAILED` (e.g., `SUCCEEDED → FAILED`, `SKIPPED → PENDING`, `FAILED → SUCCEEDED`), and inserting a delivery directly as `SUCCEEDED` or `FAILED`.
  * **Code-level guard:** `DeliveryStatus.canTransitionTo(target)` validates allowed transitions in the domain entity (`markSucceeded()`, `markFailed()`, `markSkipped()`), throwing `IllegalStateException` on illegal transitions.
  * **Database-level guard:** Every status update uses an atomic conditional update (`UPDATE delivery SET status = :next, updated_at = now() WHERE id = :id AND status = 'PENDING'`) and asserts `affectedRows == 1`, preventing concurrent or stale writes from overwriting a terminal state. A `CHECK` constraint enforces valid enum values.
* **Post-HTTP DB Update Failure (Split-Brain Edge Case):**
  * Because HTTP calls run outside database transactions (§1.1), a `2xx` HTTP response can succeed right before the subsequent `INSERT delivery_attempt` + `UPDATE delivery SET status = 'SUCCEEDED'` transaction fails (e.g., DB outage or process crash).
  * **Receiver state:** Already received and processed the `POST` request with `webhook-id: msg_<uuidv7>`.
  * **Database state:** `delivery.status` remains `PENDING` with **0** `delivery_attempt` rows.
  * **v0.1 vs v0.2 impact:** In **v0.1**, the record stays `PENDING` (visible via `GET .../deliveries`). In **(v0.2)**, the dispatcher picks up the `PENDING` row and re-sends the request with the **same `webhook-id`**, producing at-least-once delivery; idempotent receivers deduplicate via `webhook-id` (see §6).

## 5. API Contract (v0.1)

* Base path `/api/v1`.
* Error bodies use RFC 9457 ProblemDetail (`application/problem+json`).
* **Authentication & Fail-Closed Demo Mode (OQ-1 decision):**
  * **Default (Fail-Closed):** `ILETKA_API_KEY` is required on startup. If `ILETKA_API_KEY` is missing/blank and `ILETKA_DEMO_MODE` is not explicitly set to `true`, the application **refuses to start**. When running normally, all `/api/v1/**` endpoints require `Authorization: Bearer <token>` (missing/invalid → `401 Unauthorized` ProblemDetail).
  * **Explicit Demo Mode (`ILETKA_DEMO_MODE=true`):** Unauthenticated visitors are strictly limited to `app_demo` with the following per-endpoint policy (requests with a valid `Authorization: Bearer <ILETKA_API_KEY>` bypass demo restrictions):
    * **Allowed without auth (only for `app_demo`):** `GET /apps/app_demo`, `GET /apps/app_demo/endpoints`, `GET /apps/app_demo/endpoints/{endpointId}`, `POST /apps/app_demo/messages`, `GET /apps/app_demo/messages/{messageId}/deliveries`.
    * **Forbidden (`403 Forbidden` ProblemDetail) without auth:** `POST /apps`, `POST/PATCH/DELETE /apps/app_demo/endpoints/**`, and any route targeting an `appId != app_demo`.

### 5.1 Applications (OQ-2 decision)
* `POST /apps`: `201 Created` (returns generated `id` with `app_` prefix and `name`). Requires `ILETKA_API_KEY` even in demo mode.
* `GET /apps/{appId}`: `200 OK` or `404 Not Found`.
* A pre-seeded demo application (`app_demo`) with internal demo receiver endpoints is created on startup/migration when `ILETKA_DEMO_MODE=true` so demo visitors can send events immediately without creating an app first.

### 5.2 Endpoints
* `POST /apps/{appId}/endpoints`: `201 Created` (returns ID). Errors: `422` (Limit exceeded, invalid URL, unallowed host).
* `GET`, `PATCH`, `DELETE` operations supported. Non-existent ID → `404`.

### 5.3 Messages (Ingest) & Delivery Logs
* `POST /apps/{appId}/messages`: `202 Accepted` (returns generated `id`).
  * **Event Type Transport (`X-Event-Type` header):** `eventType` is passed as the required HTTP header `X-Event-Type` (`^[a-zA-Z0-9\-_.]+$`, max 256 chars), while the HTTP body is the **raw JSON payload** itself.
    * *Rationale:* Using a JSON envelope (`{eventType, payload}`) would require parsing and re-serializing `payload` with Jackson, breaking byte-for-byte payload preservation needed for v0.3 HMAC signatures. A query parameter would leak event types into access logs and proxy caches. A dedicated header keeps the request body untouched (validated as well-formed JSON and stored verbatim as `TEXT`).
  * **Rationale for 202:** Although v0.1 processes deliveries synchronously (taking up to ~21s if receivers timeout), we return `202 Accepted` to maintain the exact API contract for v0.2, where the ingest process will become fully asynchronous.
  * Errors: `400` (Missing/invalid `X-Event-Type` or invalid JSON), `413` (> 256 KB limit), `415` (Not JSON).
* `GET /apps/{appId}/messages/{messageId}/deliveries`: `200 OK` (returns deliveries with `status` and `attempts`, including HTTP status code and failure reason). Non-existent ID → `404`.
  * **Response Body Exposure (SSRF Defense-in-Depth):** `delivery_attempt.response_body` is stored truncated at 4 KB in the DB. In demo mode, `responseBody` is only included in API responses for built-in internal demo receivers (omitted for any other host) to avoid turning an allowlist misconfiguration into a full-read SSRF (see OQ-6).

### 5.4 Outgoing Delivery Request
* Headers: `webhook-id`, `webhook-timestamp` (Unix epoch seconds), `User-Agent: iletka/0.1`.
* Only `2xx` counts as `SUCCEEDED`. `3xx`, `4xx`, `5xx` count as `FAILED`.

## 6. What If...?

| Scenario | v0.1 behavior | Verification |
|---|---|---|
| Subscriber doesn't respond for 30 s | `FAILED` / `TIMEOUT` after 5 s. The ingest response is delayed, but by at most ~21 s. | |
| Subscriber returns `500` | `FAILED` / `HTTP_ERROR`, single attempt. | Receiver sees exactly 1 request. |
| Subscriber returns `302` | `FAILED` / `REDIRECT`, redirect not followed. | No request reaches the redirect target. |
| Subscriber returns a very large response | First 4 KB is read, the rest discarded. | Memory usage stays flat. |
| Process crashes after commit | Record stays `PENDING`. | Picked up by the v0.2 dispatcher. |
| Endpoint is manually disabled | Delivery is marked `SKIPPED`. | **No** `delivery_attempt` row is created. |
| DNS Rebinding attack | Blocked. Allowlist validation happens at delivery time upon DNS resolution. | |
| Two concurrent requests create the 3rd and 4th endpoint for the same app | Parent `application` row is locked (`SELECT ... FOR UPDATE`) before counting and inserting. One request succeeds (`201`), the other fails with `422`. | Concurrent test with 2 existing endpoints: one `201`, one `422`, and exactly 3 endpoints in DB. |
| Flood of concurrent `POST /messages` requests in demo mode (no rate limit) | **Accepted risk until February (v0.2):** Each synchronous ingest can hold a server thread for up to ~21 s, so a few hundred concurrent requests can exhaust threads and stall the service. Resolved in v0.2 via async dispatch and rate limiting. | Accepted risk for v0.1; no rate-limit verification until v0.2. |
| HTTP `2xx` succeeds, then post-delivery `UPDATE delivery SET status` / `INSERT delivery_attempt` fails | Receiver already processed the request (`webhook-id: msg_<uuidv7>`). DB still shows `delivery.status = 'PENDING'` with 0 `delivery_attempt` rows. In v0.1 it stays `PENDING`; in v0.2 the dispatcher re-sends with the same `webhook-id` (at-least-once delivery; receiver deduplicates). | Fault-injection test where DB throws on status-update TX after mock HTTP `200`: receiver got 1 request, DB row stays `PENDING` with 0 attempts. |

## 7. Open Questions

* ~~**OQ-1 — Authentication:**~~ **Resolved (fail-closed):** `ILETKA_API_KEY` is mandatory on startup unless `ILETKA_DEMO_MODE=true` is explicitly set (otherwise the app refuses to boot). In demo mode, unauthenticated visitors are strictly limited to `app_demo` read + message ingest endpoints (`POST /apps` and all endpoint mutations return `403`).
* ~~**OQ-2 — Application Creation:**~~ **Resolved:** Minimal `POST /api/v1/apps` + `GET /api/v1/apps/{appId}` endpoints (always requiring `ILETKA_API_KEY`), plus a pre-seeded `app_demo` application when `ILETKA_DEMO_MODE=true`. Full multi-tenant auth/ownership is deferred to later versions.
* **OQ-3 — Log Retention:** GitHub keeps 3 days. Demo data is already reset nightly. Does v0.1 need a separate retention policy?
* **OQ-4 — Ping Event:** Should a ping event be sent on registration? Deferred to v0.3 with signing?
* ~~**OQ-5 — Endpoint deletion:**~~ **Resolved:** Soft delete (`endpoint.deleted_at = now()`) with `ON DELETE RESTRICT` on `delivery.endpoint_id`. Preserves delivery/attempt audit logs, frees the 3-endpoint slot immediately, excludes the endpoint from future fan-outs, and lets the v0.2 dispatcher transition any lingering `PENDING` deliveries to `SKIPPED`. Soft-deleted endpoints return `404` on subsequent `GET`/`PATCH`/`DELETE`.
* **OQ-6 — Response Body Exposure (Full-Read SSRF Defense):** In demo mode, `responseBody` is only returned for built-in internal demo receivers. Should authenticated self-hosted API calls (`GET .../deliveries`) also omit `responseBody` by default (opt-in flag or DB-only) so that an allowlist misconfiguration never becomes a full-read SSRF?

## Changelog
* **2026-12-01:** Added immutable `target_url` snapshot column to `delivery_attempt` (§3).
* **2026-12-01:** Expanded §4 Delivery State Machine (`stateDiagram-v2`, transition table with `v0.1` vs `(v0.2)` markers, direct `SKIPPED` rationale, terminal/forbidden transition guards, and post-HTTP DB failure scenario in §4 and §6).
* **2026-12-01:** Added §3 Domain Model (5-entity Mermaid `erDiagram`, column/immutability specs, cardinality & soft-delete policy resolving OQ-5, `TEXT[]` filter_types decision, uniqueness constraints and query-mapped indexes).
* **2026-12-01:** Fixed fail-open demo auth (explicit `ILETKA_DEMO_MODE=true` + fail-fast startup + per-endpoint policy), specified `X-Event-Type` header for raw payload preservation, corrected v0.1 idempotency story, restricted `responseBody` exposure and added OQ-6.
* **2026-12-01:** Restructured scope decisions, added What If section (including concurrent endpoint cap), added §2 Actors & User Stories, resolved OQ-1 and OQ-2, aligned §5 API contract.