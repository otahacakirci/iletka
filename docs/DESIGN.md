# iletka — Design Doc v0.1

> Release deadline: **2026-12-20** · single developer · Java 25, Spring Boot 4.2, PostgreSQL, OkHttp.

## 1. Scope

### 1.1 In scope (v0.1)

* **Endpoint Registration (F1):** Subscription CRUD operations.
  * Aligning with the `App → Endpoint` hierarchy.
  * Maximum 3 active endpoints (`deleted_at IS NULL`, disabled endpoints included) per application. The cap bounds a single dispatch task to at most 3 × 7 s = 21 s, which the shutdown drain budget (§5.4) depends on.
* **Event Types & Filtering (F2):** Simple string-based filtering (`^[a-zA-Z0-9\-_.]+$`, max 256 chars). An empty filter list receives all events. No JSONSchema validation.
* **Payload Format & Event ID (F3):**
  * The payload is stored as the exact bytes received (`BYTEA` / `byte[]`) and is never decoded to `String` or re-serialized. Reason: subscribers must receive the JSON exactly as the sender produced it — key order, duplicate keys, number formatting (`1.0` vs `1`) and big-number precision are preserved.
  * This is **not** required by v0.3 HMAC signing: a signature only needs the signed bytes to equal the sent bytes.
  * The server generates a UUIDv7 chronological ID prefixed with `msg_` (using the `uuid-creator` library).
* **Ingest Validation:**
  * Body ≤ 256 KB, enforced by the application while streaming the request body (§5.1).
  * `Content-Type: application/json` only; a `charset` parameter, if present, must be UTF-8.
  * The body must be valid UTF-8 and exactly one well-formed JSON value.
* **Asynchronous Single-Attempt Delivery & Timeouts (F5):**
  * Ingest commits the message and its deliveries, hands the delivery task to a bounded in-process executor and returns `202 Accepted` immediately (§5). No retries and no persistent queue (v0.2).
  * The endpoints of one message are called sequentially within one task.
  * HTTP client: OkHttp. 2 s connect timeout, 5 s read timeout, 7 s total `callTimeout` per endpoint call. The 7 s cap covers connect, TLS, headers and body; it does **not** cover DNS resolution (§1.3).
  * HTTP calls are always made outside any database transaction.
  * Redirects, silent connection retries and JVM proxy settings are disabled in the HTTP client (§7.4).
* **Delivery Logs (F8):**
  * Deliveries (`delivery`) and attempts (`delivery_attempt`) are stored in separate tables.
  * At most 4096 bytes of the subscriber response body are read; the stored value is a lossy text preview (§7.5).
* **Security & Allowlist (F12):** URL and SSRF policy in §7: `https` on port 443 only, exact host allowlist, a single URL parser (`HttpUrl`), validation at registration **and** at delivery time, resolved-IP checks against a private/reserved deny list.
* **Authentication:** One global API key plus an optional previous key for rotation (§6.1).
* **Local Demo:** `git clone` + `docker compose up` with a seeded example (§8.3).

### 1.2 Out of scope (later versions)

* **Signing & Replay Protection (F4):** Deferred to v0.3. Requires holistic design. README will state: "v0.1 deliveries are unsigned."
* **Retries & Persistent Asynchronous Dispatch (F6):** Deferred to v0.2. `Retry-After` headers are ignored.
* **Manual Redelivery (F7):** Deferred to v0.2.
* **Automatic Endpoint Disabling (F9):** Deferred to v0.3 (circuit breaker). Manual toggling is supported.
* **Ordering Guarantees (F10):** Deferred to v0.5 (explicitly documented as non-guaranteed).
* **Signing Secret Rotation (F11):** Deferred to later versions.
* **Public hosted demo:** Deferred to v0.2. An internet-facing, unauthenticated demo requires rate limiting, quotas and trusted client-IP handling; v0.1 ships a local demo instead (§8.3).
* **Per-application keys / tenant isolation:** Deferred to later versions (§1.3).
* **Fair scheduling / per-application worker isolation:** Deferred to v0.2–v0.3.
* **Sender-side idempotency keys:** Deferred to v0.2.
* **Multi-instance deployment:** Deferred to later versions.

### 1.3 Known v0.1 limitations

The README must state each of these.

1. **Unsigned:** "v0.1 deliveries are unsigned."
2. **At-most-once delivery:** A delivery whose outcome is unknown after a crash, kill or database error is marked `ABANDONED` and is never re-sent automatically.
3. **Single instance only:** The abandonment sweeper (§5.5) assumes no other instance processes the same database.
4. **Reverse proxy required** for any non-local deployment. Request buffering (nginx `proxy_request_buffering on`, the default) must not be disabled: Tomcat's body read timeout is per read, so slow uploads would otherwise hold request threads.
5. **Delivery targets:** Only `https` on port 443 and only public IP addresses. Private-network receivers and other ports are not supported.
6. **DNS is not bounded by the 7 s cap:** JVM `InetAddress` lookups are uninterruptible, so a hanging resolver can hold a worker longer than 7 s.
7. **Shared worker pool:** One blackholing endpoint under steady load can saturate the pool and make ingest return `429` for every application. Mitigation in v0.1: the operator disables the endpoint with `PATCH`.
8. **Application is not a security boundary:** *"In v0.1, an Application is a logical grouping only, not a security or tenant boundary; the global API key grants full read and write access across all applications, so do not share a single v0.1 instance across untrusted teams or tenants."*
9. **Deploy downtime:** Each deploy may make ingest unavailable for up to 60 s while in-flight deliveries drain (§5.4).
10. **Response body preview is lossy:** Invalid UTF-8 is replaced and NUL characters are removed (§7.5).

## 2. Actors & User Stories

### 2.1 Event-Sending Developer
*Integrates `iletka` into their own backend to dispatch webhooks and debug delivery failures.*

1. **Register and filter an endpoint**
   * *As an event-sending developer, I want to register a subscriber URL with optional event-type filters under my application, so that I can start routing domain events to that endpoint within 5 minutes.*
   * **Acceptance criteria:**
     * `POST /api/v1/apps/{appId}/endpoints` with an allowlisted `https` URL on port 443 and `eventTypes` matching `^[a-zA-Z0-9\-_.]+$` (max 256 chars) returns `201 Created` containing the generated endpoint `id` and the canonical `url` (§7.1).
     * Exceeding 3 endpoints for the app, an invalid URL (including userinfo, a fragment, an IP-literal host, a non-`https` scheme or a port other than 443), a disallowed host, or a URL whose canonical form is already registered on the app returns `422 Unprocessable Entity` with an RFC 9457 `application/problem+json` body.

2. **Publish an event and get a trackable ID**
   * *As an event-sending developer, I want to publish a raw JSON event with an `X-Event-Type` header and immediately receive a server-generated message ID, so that I can correlate my application logs with outgoing webhook deliveries without payload re-serialization.*
   * **Acceptance criteria:**
     * `POST /api/v1/apps/{appId}/messages` with `Content-Type: application/json` (optionally `; charset=utf-8`), a valid `X-Event-Type` header (`^[a-zA-Z0-9\-_.]+$`, max 256 chars) and a valid UTF-8 JSON body (≤ 256 KB) returns `202 Accepted` without waiting for delivery, with body `{"id": "msg_<uuidv7>", "deliveryCount": <n>}`.
     * `deliveryCount` is the number of delivery rows (`PENDING` + `SKIPPED`) created for the message. `0` means no active endpoint matched the event type.
     * Missing/invalid `X-Event-Type`, invalid UTF-8 or invalid JSON returns `400`; payloads > 256 KB return `413`; a non-JSON `Content-Type` or a non-UTF-8 `charset` returns `415`; a saturated dispatch pool returns `429`. All errors are `application/problem+json`.

3. **Inspect delivery status and failure details**
   * *As an event-sending developer, I want to query the delivery log and attempt details for a published message, so that I can verify whether each subscriber succeeded, failed, was skipped or is still in progress.*
   * **Acceptance criteria:**
     * `GET /api/v1/apps/{appId}/messages/{messageId}/deliveries` returns `200 OK` with each delivery's `status` (`PENDING`, `SUCCEEDED`, `FAILED`, `SKIPPED` or `ABANDONED`) and `attempts` (HTTP status code, error code and the lossy `responseBody` preview).
     * Querying a non-existent `appId` or `messageId` returns `404 Not Found` (`application/problem+json`).

4. **Manually pause a broken endpoint**
   * *As an event-sending developer, I want to manually disable an endpoint without deleting it, so that I can stop sending traffic to a failing subscriber while keeping its configuration and audit trail.*
   * **Acceptance criteria:**
     * `PATCH /api/v1/apps/{appId}/endpoints/{endpointId}` with `{"disabled": true}` returns `200 OK`.
     * Subsequent matching messages record a delivery with status `SKIPPED` and create **no** `delivery_attempt` row.

5. **Manually redeliver a failed message `(v0.2)`**
   * *As an event-sending developer, I want to trigger a manual redelivery for a failed delivery after the subscriber recovers, so that I do not have to re-emit the event from my application.*
   * **Acceptance criteria:**
     * Deferred to `(v0.2)` (not implemented in v0.1). It will append a new `delivery_attempt` while preserving the original `webhook-id`.
     * `FAILED` deliveries may be redelivered. `ABANDONED` deliveries (outcome unknown, the receiver may already have processed them) are redelivered only on an explicit operator request, never automatically.

### 2.2 Endpoint Owner (Subscriber)
*Operates the HTTP receiver that consumes webhook events dispatched by `iletka`.*

1. **Prepare for idempotent deduplication via `webhook-id`**
   * *As an endpoint owner, I want every incoming webhook request to include a stable `webhook-id` and `webhook-timestamp` header alongside the exact raw payload, so that my receiver is ready for idempotent deduplication when retries and redelivery arrive in v0.2.*
   * **Acceptance criteria:**
     * Every outgoing request includes `Content-Type: application/json`, `webhook-id` (`msg_<uuidv7>`), `webhook-timestamp` (Unix epoch seconds) and `User-Agent: iletka/0.1`, and delivers the ingested payload byte-for-byte.
     * **Honest v0.1 limitation:** Delivery is at-most-once. `iletka` does not retry, does not support manual redelivery and disables OkHttp's silent connection retries, so it never sends the same delivery twice on its own. Ingest returns before delivery, so `iletka`'s own latency does not trigger sender-side timeouts and retries. If the event sender posts the same event twice anyway, each ingest generates a new `msg_` ID and `webhook-id` cannot deduplicate it; sender-side idempotency keys and retries/redelivery (which reuse `webhook-id`) arrive in `(v0.2)`.

2. **Receive only subscribed event types**
   * *As an endpoint owner, I want to filter my subscription to specific `eventTypes` (or leave the list empty to receive all), so that my receiver is not flooded with unrelated events.*
   * **Acceptance criteria:**
     * An endpoint registered with `eventTypes: ["order.created"]` receives a `POST` for `order.created` and receives **no** HTTP request for `user.deleted`.
     * An endpoint registered with an empty `eventTypes` list (`[]`) receives every event published to its application.

3. **Rely on a predictable HTTP status and timeout contract**
   * *As an endpoint owner, I want clear rules on which HTTP statuses count as success and how long `iletka` waits, so that I can implement a compliant receiver handler.*
   * **Acceptance criteria:**
     * Only `2xx` responses mark a delivery `SUCCEEDED`; `3xx` (redirects are not followed), `4xx` and `5xx` mark it `FAILED` after a single attempt in v0.1.
     * A connection not established within 2 s, no data for 5 s, or a whole call exceeding 7 s is aborted and recorded as `FAILED` / `TIMEOUT`.
     * Response bodies beyond 4096 bytes are not read; `iletka` closes the connection.

4. **Verify that incoming requests authentically come from `iletka` `(v0.3)`**
   * *As an endpoint owner, I want to verify an HMAC signature header on every incoming webhook, so that I can reject spoofed requests and replay attacks.*
   * **Acceptance criteria:**
     * **Honest v0.1 limitation:** v0.1 deliveries are **unsigned** (`README.md` states: *"v0.1 deliveries are unsigned"*). Endpoint owners **cannot** cryptographically verify request origin in v0.1 and must rely on network isolation (`User-Agent: iletka/0.1` is informational only, not a security boundary).
     * Deferred to `(v0.3)`: outgoing requests will carry Standard Webhooks HMAC signature headers computed over the stored payload bytes and `webhook-timestamp`.

### 2.3 Local Evaluator
*Evaluates `iletka` on their own machine with nothing installed except Docker.*

1. **Run locally and see delivery outcomes in under 2 minutes**
   * *As a local evaluator, I want to start `iletka` from a fresh clone and run a seeded example, so that I can observe `SUCCEEDED`, `FAILED`, `SKIPPED` and `TIMEOUT` outcomes within 2 minutes.*
   * **Acceptance criteria:**
     * `./scripts/init-env.sh`, `docker compose up -d` and `./scripts/seed-demo.sh` start `app`, `db` and `demo-receiver` and seed the example (§8.3).
     * The seed script creates its data through the public API and prints the application IDs and a sample `curl` command.
     * Publishing to the `demo` application yields one `SUCCEEDED`, one `FAILED` / `HTTP_ERROR` and one `SKIPPED` delivery; publishing to the `demo-timeout` application yields `FAILED` / `TIMEOUT`.

2. **Safe defaults even on a reachable machine**
   * *As a local evaluator, I want the local setup to be safe even if I run it on a machine reachable from a network, so that it never exposes a well-known credential or an open port.*
   * **Acceptance criteria:**
     * The repository contains only `.env.example`; `init-env.sh` generates a random key of at least 32 characters into `.env` if it does not exist.
     * The app refuses to start if the key is missing, shorter than 32 characters or equal to the `.env.example` placeholder.
     * The API port is published only on `127.0.0.1:8080`.
     * The `local-demo` profile logs a `WARN` line at startup.

## 3. Domain Model

Five core entities model the `Application → Endpoint` subscription hierarchy and the `Message → Delivery → DeliveryAttempt` dispatch lifecycle. All IDs are prefixed chronological UUIDv7 strings (`app_`, `ep_`, `msg_`, `del_`, `att_`).

```mermaid
erDiagram
    APPLICATION ||--o{ ENDPOINT : "owns (0..3 active)"
    APPLICATION ||--o{ MESSAGE : "ingests (0..*)"
    MESSAGE ||--o{ DELIVERY : "fans out to (0..*)"
    ENDPOINT ||--o{ DELIVERY : "targets (0..*)"
    DELIVERY ||--o{ DELIVERY_ATTEMPT : "records (0..*)"

    APPLICATION {
        text id PK "app_<uuidv7>"
        text name "NOT NULL"
        timestamptz created_at "NOT NULL, immutable"
    }

    ENDPOINT {
        text id PK "ep_<uuidv7>"
        text application_id FK "NOT NULL, immutable"
        text url "NOT NULL, canonical HttpUrl form"
        text_array filter_types "NOT NULL, default '{}'"
        boolean disabled "NOT NULL, default false"
        timestamptz created_at "NOT NULL, immutable"
        timestamptz updated_at "NOT NULL"
        timestamptz deleted_at "NULL (soft delete)"
    }

    MESSAGE {
        text id PK "msg_<uuidv7>"
        text application_id FK "NOT NULL, immutable"
        text event_type "NOT NULL, immutable"
        bytea payload "NOT NULL, raw request bytes, immutable"
        timestamptz created_at "NOT NULL, immutable"
    }

    DELIVERY {
        text id PK "del_<uuidv7>"
        text message_id FK "NOT NULL, immutable"
        text endpoint_id FK "NOT NULL, immutable"
        text status "NOT NULL (PENDING|SUCCEEDED|FAILED|SKIPPED|ABANDONED)"
        timestamptz created_at "NOT NULL, immutable"
        timestamptz updated_at "NOT NULL"
    }

    DELIVERY_ATTEMPT {
        text id PK "att_<uuidv7>"
        text delivery_id FK "NOT NULL, immutable"
        smallint attempt_number "NOT NULL, >= 1, immutable"
        text target_url "NOT NULL, canonical URL snapshot, immutable"
        smallint http_status "NULL if network/timeout error, immutable"
        text error_code "NULL on 2xx (TIMEOUT|REDIRECT|HTTP_ERROR|NETWORK_ERROR|SSRF_BLOCKED), immutable"
        text response_body "NULL, lossy preview of first <= 4096 bytes, immutable"
        integer duration_ms "NOT NULL, >= 0, immutable"
        timestamptz attempted_at "NOT NULL, immutable"
    }
```

### 3.1 Entity Definitions & Immutability

| Entity | Column | PostgreSQL Type | Nullable | Mutable after insert? | Notes |
|---|---|---|---|---|---|
| **`application`** | `id` | `TEXT` (PK) | No | No | `app_<uuidv7>`. |
| | `name` | `VARCHAR(128)` | No | Yes | Human-readable application name. |
| | `created_at` | `TIMESTAMPTZ` | No | No | Server UTC timestamp (`DEFAULT now()`). |
| **`endpoint`** | `id` | `TEXT` (PK) | No | No | `ep_<uuidv7>`. |
| | `application_id` | `TEXT` (FK → `application.id`) | No | No | Parent app; locked with `SELECT ... FOR NO KEY UPDATE` on insert to enforce the 3-endpoint cap (§3.2). |
| | `url` | `TEXT` | No | Yes (`PATCH`) | Canonical `https` URL produced by `HttpUrl` (§7.1); allowlist-validated on `POST`, on `PATCH` and at delivery time. |
| | `filter_types` | `TEXT[]` | No | Yes (`PATCH`) | `DEFAULT '{}'`. Empty array subscribes to all event types. |
| | `disabled` | `BOOLEAN` | No | Yes (`PATCH`) | `DEFAULT false`. When `true`, matching deliveries become `SKIPPED`. |
| | `created_at` | `TIMESTAMPTZ` | No | No | Creation timestamp. |
| | `updated_at` | `TIMESTAMPTZ` | No | Yes | Updated on `PATCH` or soft delete. |
| | `deleted_at` | `TIMESTAMPTZ` | Yes | Yes (`DELETE`) | `NULL` while active; set on soft delete (OQ-5). |
| **`message`** | `id` | `TEXT` (PK) | No | **Entire row immutable** | `msg_<uuidv7>`; sent as `webhook-id` header. |
| | `application_id` | `TEXT` (FK → `application.id`) | No | No | Owning application. |
| | `event_type` | `VARCHAR(256)` | No | No | Validated against `^[a-zA-Z0-9\-_.]+$` from `X-Event-Type`. |
| | `payload` | `BYTEA` | No | No | Raw request bytes, never decoded or re-serialized; ≤ 256 KB; validated as UTF-8 JSON before insert. Mapped to plain `byte[]` (no `@Lob`, §9). |
| | `created_at` | `TIMESTAMPTZ` | No | No | Ingest timestamp. |
| **`delivery`** | `id` | `TEXT` (PK) | No | No | `del_<uuidv7>`. |
| | `message_id` | `TEXT` (FK → `message.id`) | No | No | Source message. |
| | `endpoint_id` | `TEXT` (FK → `endpoint.id`) | No | No | Target endpoint. |
| | `status` | `VARCHAR(16)` | No | Yes | `CHECK (status IN ('PENDING','SUCCEEDED','FAILED','SKIPPED','ABANDONED'))`. Transitions only from `PENDING` in v0.1. |
| | `created_at` | `TIMESTAMPTZ` | No | No | Fan-out creation timestamp; the abandonment sweeper compares it with the database clock. |
| | `updated_at` | `TIMESTAMPTZ` | No | Yes | Updated when status transitions out of `PENDING`. |
| **`delivery_attempt`** | `id` | `TEXT` (PK) | No | **Entire row immutable** | `att_<uuidv7>`. Append-only audit log. |
| | `delivery_id` | `TEXT` (FK → `delivery.id`) | No | No | Parent delivery. |
| | `attempt_number` | `SMALLINT` | No | No | `CHECK (attempt_number >= 1)`. Always `1` in v0.1; increments in v0.2 retries/redelivery. |
| | `target_url` | `TEXT` | No | No | Immutable snapshot of the canonical `endpoint.url` used for this attempt (preserves audit accuracy if the URL is later changed via `PATCH`). |
| | `http_status` | `SMALLINT` | Yes | No | Response HTTP status code (`NULL` if the connection failed, timed out or was blocked by the SSRF check). |
| | `error_code` | `VARCHAR(32)` | Yes | No | `NULL` on `2xx`; otherwise `TIMEOUT`, `REDIRECT`, `HTTP_ERROR`, `NETWORK_ERROR` or `SSRF_BLOCKED`. |
| | `response_body` | `TEXT` | Yes | No | Lossy preview: the first ≤ 4096 bytes read, decoded as UTF-8 with replacement and with `U+0000` removed (§7.5). Re-encoded it can exceed 4096 bytes (each invalid byte becomes the 3-byte `U+FFFD`), so there is **no** byte-length `CHECK`. `NULL` if no response was received. |
| | `duration_ms` | `INTEGER` | No | No | `CHECK (duration_ms >= 0)`. End-to-end attempt latency in milliseconds. |
| | `attempted_at` | `TIMESTAMPTZ` | No | No | Timestamp when the HTTP request was initiated (matches `webhook-timestamp`). |

### 3.2 Relationships, Cardinalities & Deletion Behavior (OQ-5 Decision)

| Relationship | Cardinality | Foreign Key & `ON DELETE` | Rationale & Behavior |
|---|---|---|---|
| `application → endpoint` | `1 : 0..3` (active) | `endpoint.application_id` (`ON DELETE RESTRICT`) | Max 3 active (`deleted_at IS NULL`) endpoints per app, enforced transactionally (see below). |
| `application → message` | `1 : 0..*` | `message.application_id` (`ON DELETE RESTRICT`) | Applications with historical messages cannot be hard-deleted accidentally. |
| `message → delivery` | `1 : 0..*` | `delivery.message_id` (`ON DELETE RESTRICT`) | `0` deliveries if no active endpoint matches `event_type`; up to `3` in v0.1. Audit history is preserved. |
| `endpoint → delivery` | `1 : 0..*` | `delivery.endpoint_id` (`ON DELETE RESTRICT`) | **Soft delete on `endpoint` (OQ-5):** `DELETE /apps/{appId}/endpoints/{endpointId}` sets `deleted_at = now()` instead of removing the row. |
| `delivery → delivery_attempt` | `1 : 0..*` | `delivery_attempt.delivery_id` (`ON DELETE RESTRICT`) | `0` attempts when `PENDING`, `SKIPPED` or `ABANDONED`; `1` in v0.1 when `SUCCEEDED`/`FAILED`; `1..N` in v0.2 with retries/redelivery. |

* **Enforcing the 3-endpoint cap:**
  * Inside one transaction: (1) `SELECT ... FROM application WHERE id = $1 FOR NO KEY UPDATE`, (2) `SELECT count(*) FROM endpoint WHERE application_id = $1 AND deleted_at IS NULL`, (3) `INSERT`.
  * Steps (1) and (2) must be **separate statements in this order**. Under READ COMMITTED each statement takes a new snapshot, so the count sees an endpoint committed by a transaction that held the lock before. Combining them in one statement (e.g. a CTE) would count from the pre-lock snapshot and let a 4th endpoint through.
  * `FOR NO KEY UPDATE` instead of `FOR UPDATE`: message inserts take `FOR KEY SHARE` on the application row through the foreign key check. `FOR UPDATE` conflicts with that lock; `FOR NO KEY UPDATE` does not, so ingest never waits for endpoint creation, while two concurrent endpoint creations still serialize.
* **Why soft delete for endpoints (OQ-5):**
  * Hard-deleting with `ON DELETE CASCADE` would wipe historical `delivery` and `delivery_attempt` logs (violating F8).
  * Hard-deleting with `ON DELETE SET NULL` would erase which endpoint a historical delivery targeted.
  * Soft-deleting (`deleted_at = now()`) preserves the full audit trail, immediately frees a slot under the 3-endpoint cap (`WHERE deleted_at IS NULL`) and excludes the endpoint from future fan-outs.
  * `PENDING` deliveries left behind by a crash are marked `ABANDONED` by the sweeper (§5.5), independent of the endpoint's state.
  * Subsequent `GET`, `PATCH` or `DELETE` calls against a soft-deleted endpoint return `404 Not Found`.

### 3.3 Filter Types Storage Decision (`TEXT[]` vs Join Table)

* **Decision:** Store `filter_types` as a PostgreSQL array column (`TEXT[] NOT NULL DEFAULT '{}'`) directly on `endpoint`.
* **Rationale:**
  1. **Zero extra joins on the hot path:** Ingest fan-out loads all active endpoints for an app (`SELECT * FROM endpoint WHERE application_id = $1 AND deleted_at IS NULL` — at most 3 rows in v0.1). Keeping `filter_types` inline avoids a join or N+1 query on every message.
  2. **Clean empty-set semantics:** `'{}'` unambiguously means "receive all event types" without nullable columns or missing-row checks.
  3. **Atomic updates:** `PATCH /endpoints/{id}` replaces the filter list in a single-row `UPDATE` instead of diffing/deleting/inserting rows in a join table.

### 3.4 Uniqueness Constraints & Indexes

| Name | Table & Definition | Type | Rationale / Query Served |
|---|---|---|---|
| `idx_endpoint_app_active` | `endpoint (application_id) WHERE deleted_at IS NULL` | Partial B-tree | Serves active endpoint listing, the 3-endpoint cap `COUNT(*)` and message fan-out (`WHERE application_id = $1 AND deleted_at IS NULL`). |
| `uq_endpoint_app_url_active` | `endpoint (application_id, url) WHERE deleted_at IS NULL` | Partial Unique | Prevents registering the same **canonical** URL twice on one app (case, default port and trailing-dot variants collapse to one string, §7.1) while still allowing re-registration after soft delete (duplicate → `422`). |
| `idx_message_app_created` | `message (application_id, created_at DESC)` | B-tree | Serves chronological message listing per app (`WHERE application_id = $1 ORDER BY created_at DESC LIMIT $2`) and app-scoped message lookups. |
| `uq_delivery_message_endpoint` | `delivery (message_id, endpoint_id)` | Unique | Enforces at most one delivery per `(message, endpoint)` pair; leading column `message_id` also serves `GET /apps/{appId}/messages/{messageId}/deliveries`. |
| `idx_delivery_endpoint_created` | `delivery (endpoint_id, created_at DESC)` | B-tree | Serves per-endpoint delivery history queries (`WHERE endpoint_id = $1 ORDER BY created_at DESC LIMIT $2`). |
| `idx_delivery_pending` | `delivery (created_at) WHERE status = 'PENDING'` | Partial B-tree | Serves the v0.1 abandonment sweeper (`WHERE status = 'PENDING' AND created_at < now() - interval '2 minutes'`) and v0.2 dispatcher polling; stays near-empty once deliveries complete. |
| `uq_attempt_delivery_number` | `delivery_attempt (delivery_id, attempt_number)` | Unique | Guarantees unique sequential `attempt_number` per delivery; leading column `delivery_id` serves attempt hydration (`WHERE delivery_id = ANY($1) ORDER BY attempt_number ASC`). |

## 4. Delivery State Machine

Deliveries start in `PENDING` (when an active matching endpoint is enabled) or directly in `SKIPPED` (when the endpoint is manually disabled). State transitions occur outside the HTTP call's network I/O, so database connections are never held open during subscriber calls.

```mermaid
stateDiagram-v2
    [*] --> PENDING : Ingest fan-out (endpoint enabled)
    [*] --> SKIPPED : Ingest fan-out (endpoint disabled)

    PENDING --> SUCCEEDED : HTTP 2xx received
    PENDING --> FAILED : Non-2xx / Timeout / Redirect / Network error / SSRF blocked
    PENDING --> ABANDONED : Still PENDING after 2 min (crash, kill, DB error)
    PENDING --> SKIPPED : Endpoint disabled or deleted before dispatch (v0.2)
    FAILED --> PENDING : Manual redelivery (v0.2)
    ABANDONED --> PENDING : Explicit operator redelivery only (v0.2)

    SUCCEEDED --> [*]
    SKIPPED --> [*]
    FAILED --> [*] : Terminal in v0.1
    ABANDONED --> [*] : Terminal in v0.1
```

### 4.1 State Transitions

| Source State | Event / Condition | Target State | Triggered By | Version |
|---|---|---|---|---|
| `[*]` (New) | Message ingested and matching active endpoint has `disabled = false` | `PENDING` | Ingest service (`POST /messages`) | `v0.1` |
| `[*]` (New) | Message ingested and matching active endpoint has `disabled = true` | `SKIPPED` | Ingest service (`POST /messages`) | `v0.1` |
| `PENDING` | Outgoing HTTP call returns `2xx` | `SUCCEEDED` | In-process worker (`v0.1`) / persistent worker (`v0.2`) | `v0.1` |
| `PENDING` | Outgoing HTTP call fails (`3xx`, `4xx`, `5xx`, `TIMEOUT`, `NETWORK_ERROR`, `SSRF_BLOCKED`) | `FAILED` | In-process worker (`v0.1`) | `v0.1` |
| `PENDING` | Row still `PENDING` 2 minutes after `created_at` (process crash or kill, failed result write) | `ABANDONED` | Abandonment sweeper (§5.5) | `v0.1` |
| `PENDING` | Retry budget exhausted after non-`2xx` / transport failure | `FAILED` | Persistent worker (`v0.2`) | `(v0.2)` |
| `PENDING` | Endpoint found `disabled = true` or `deleted_at IS NOT NULL` at dispatch time | `SKIPPED` | Persistent worker (`v0.2`) | `(v0.2)` |
| `FAILED` | Operator triggers manual redelivery (`POST .../deliveries/{id}/redeliver`) | `PENDING` | Redelivery API (`v0.2`) | `(v0.2)` |
| `ABANDONED` | Operator explicitly requests redelivery, accepting a possible duplicate (same `webhook-id`) | `PENDING` | Redelivery API (`v0.2`) | `(v0.2)` |

### 4.2 Design Decisions & Guardrails

* **Why `SKIPPED` is created directly (not `PENDING → SKIPPED`) in v0.1:**
  * At ingest fan-out time, if `endpoint.disabled == true`, the `delivery` row is inserted directly with `status = 'SKIPPED'` and **no** `delivery_attempt` row is created.
  * Direct creation keeps the `idx_delivery_pending` partial index clean, skips a pointless `INSERT (PENDING)` + `UPDATE (SKIPPED)` round-trip, and guarantees a disabled endpoint's delivery is never left in `PENDING` and later reported as `ABANDONED`.
  * The `PENDING → SKIPPED` transition only applies in `(v0.2)` (see OQ-7 for the v0.1 dispatch window).
* **Why `ABANDONED` is a separate status (not `FAILED`):**
  * `FAILED` means `iletka` observed a failure. `ABANDONED` means the outcome is **unknown**: the receiver may already have processed the request (e.g. a `2xx` arrived and then the result write failed).
  * Merging the two would let v0.2 manual redelivery re-send deliveries that the receiver already processed.
  * `ABANDONED` deliveries have **0** `delivery_attempt` rows. No attempt row is ever fabricated for an attempt that may not have happened.
* **Terminal States:**
  * In **v0.1**, `SUCCEEDED`, `FAILED`, `SKIPPED` and `ABANDONED` are all **terminal** — once a delivery leaves `PENDING`, it never transitions again.
  * In **(v0.2)**, `SUCCEEDED` and `SKIPPED` remain permanently terminal; `FAILED` can be re-opened via manual redelivery; `ABANDONED` only via an explicit operator request, never automatically.
* **Forbidden Transitions & Enforcement:**
  * **Forbidden in v0.1:** Any transition out of a terminal state, and inserting a delivery directly as `SUCCEEDED`, `FAILED` or `ABANDONED`.
  * **Enforcement lives in the database:** Every status update is an atomic conditional update (`UPDATE delivery SET status = :next, updated_at = now() WHERE id = :id AND status = 'PENDING'`) whose affected-row count is checked, and a `CHECK` constraint enforces valid enum values. There is no separate code-level transition table.
* **Recording a delivery result (one transaction, in this order):**
  1. Run the conditional `UPDATE delivery ... WHERE status = 'PENDING'`.
  2. If exactly 1 row changed: `INSERT` the `delivery_attempt` row and commit.
  3. If 0 rows changed (the sweeper already marked the delivery `ABANDONED`): roll back, write **no** attempt row, and log a `WARN` line with the delivery id, HTTP status and error code so the real outcome is not lost.
* **Post-HTTP DB Update Failure (Split-Brain Edge Case):**
  * Because HTTP calls run outside database transactions, a `2xx` HTTP response can succeed right before the result transaction fails (e.g. DB outage or process crash).
  * **Receiver state:** Already received and processed the `POST` request with `webhook-id: msg_<uuidv7>`.
  * **Database state:** `delivery.status` remains `PENDING` with **0** `delivery_attempt` rows until the sweeper marks it `ABANDONED` (within ~3 minutes).
  * It is never re-sent automatically, in v0.1 or v0.2. An operator may explicitly redeliver it in v0.2; idempotent receivers deduplicate via the unchanged `webhook-id`.

## 5. Ingest & Dispatch Pipeline

### 5.1 Ingest Request Flow (`POST /apps/{appId}/messages`)

1. The API key filter authenticates the request (§6.1).
2. Before reading the body: validate `Content-Type` and `charset` (`415`) and `X-Event-Type` (`400`).
3. If `Content-Length` is present and > 262,144 bytes → `413` without reading the body.
4. `dispatchPermits.tryAcquire()`; no permit → `429` (§5.2). From here on, every failure path releases the permit.
5. Read the body from `HttpServletRequest.getInputStream()` (no `@RequestBody`), counting bytes; at byte 262,145 stop reading → `413`. This also covers chunked requests and false `Content-Length` values.
6. Validate the bytes: a strict UTF-8 decoder (`CodingErrorAction.REPORT`) → `400` on invalid UTF-8; then a streaming `JsonParser` from the shared `JsonFactory` iterates `nextToken()` over the whole input, requiring exactly one root value and no trailing data → `400` otherwise. No tree (`readTree`) is built.
7. A short `@Transactional` method on a separate bean inserts the `message`, loads active endpoints, inserts `PENDING`/`SKIPPED` `delivery` rows and commits (a few milliseconds).
8. After the commit, outside any transaction: if at least one delivery is `PENDING`, submit the task to the executor. A `submitted` flag guards the permit: if anything throws before the task is accepted, the permit is released on the same thread. If there is nothing to dispatch, the permit is released immediately.
9. Return `202 Accepted` with `{"id", "deliveryCount"}`.

If a committed message's task is never run (should not happen with consistent sizing, §5.2), its deliveries stay `PENDING` and are marked `ABANDONED` by the sweeper.

### 5.2 Executor & Backpressure

* `ThreadPoolTaskExecutor` with `corePoolSize = 10`, `maxPoolSize = 10`, `queueCapacity = 10`, `AbortPolicy`. (The defaults — core 1, unbounded queue — would run a single thread forever.)
* `Semaphore(20)` = 10 running + 10 queued tasks. Because permits never exceed pool + queue capacity, accepted tasks are never rejected after commit. The worker releases its permit in `finally`.
* One task = one message; its `PENDING` endpoints are called sequentially, so a task takes at most 3 × 7 s = 21 s (plus DNS, §1.3).

### 5.3 Worker (per delivery)

1. Load the endpoint row and run `canonicalizeAndValidate()` again (§7.1). The allowlist may have changed since registration; a failure records `FAILED` / `SSRF_BLOCKED`.
2. Execute the HTTP call (§7.3–§7.5).
3. Record the result as described in §4.2.

### 5.4 Graceful Shutdown Budget

| Layer | Setting | Value |
|---|---|---|
| Dockerfile | `ENTRYPOINT` in exec (JSON array) form, so `SIGTERM` reaches the JVM instead of a shell | — |
| Executor | `waitForTasksToCompleteOnShutdown = true`, `awaitTerminationSeconds` | 45 s |
| Spring | `server.shutdown = graceful`, `spring.lifecycle.timeout-per-shutdown-phase` | 50 s |
| Docker Compose | `stop_grace_period` | 60 s |

* Worst-case drain: 10 running + 10 queued tasks × 21 s ≈ 42 s, inside the 45 s executor budget.
* The executor bean is declared `@DependsOn("dataSource")`, so the connection pool closes only after the drain. A shutdown-order test verifies this.
* Anything that exceeds the budget (e.g. a hanging DNS lookup) stays `PENDING` and becomes `ABANDONED`.

### 5.5 Abandonment Sweeper

* A `@Scheduled(fixedDelay = 60 s)` method on a separate bean runs: `UPDATE delivery SET status = 'ABANDONED', updated_at = now() WHERE status = 'PENDING' AND created_at < now() - interval '2 minutes'`.
* It uses only the database clock. The 2-minute threshold is above the 42 s worst-case task lifetime.
* There is **no** startup sweep: the periodic sweeper also covers deliveries left by a crash (visible as `PENDING` for at most ~3 minutes) and avoids transactional work in `@PostConstruct` (§9).
* Requires a single instance (§1.3).

## 6. API Contract (v0.1)

* Base path `/api/v1`.
* Error bodies use RFC 9457 ProblemDetail (`application/problem+json`).

### 6.1 Authentication (OQ-1 decision)

* **Startup (fail-closed):** `ILETKA_API_KEY` is required. The application **refuses to start** if it is missing, blank, shorter than 32 characters or equal to the `.env.example` placeholder. Startup error messages never print key values.
* **Rotation:** An optional `ILETKA_API_KEY_PREVIOUS` is accepted under the same rules. During rotation the new key goes into `ILETKA_API_KEY` and the old one into `ILETKA_API_KEY_PREVIOUS`; both are valid until every sender has switched. Two separate variables (not a comma-separated list) let keys contain any character.
* **Requests:** All `/api/v1/**` endpoints require `Authorization: Bearer <key>` matching the current or the previous key; missing/invalid → `401 Unauthorized` ProblemDetail.
* **Comparison:** The SHA-256 digests of the presented and configured keys are compared with `MessageDigest.isEqual`, so neither content nor length differences leak through timing.
* **Rotation visibility:** Every authenticated request logs which key matched (`current` / `previous`), never the key itself. Remove `ILETKA_API_KEY_PREVIOUS` only after its usage has stayed at 0 for several days.
* **Logging:** The `Authorization` header is never logged; any request-logging filter must mask it.
* **Actuator:** Only `/actuator/health` is exposed, with `show-details: never`. `/actuator/**` is outside the `/api/v1/**` auth filter, so no other actuator endpoint may be exposed.
* **Scope:** An application is not a security boundary (§1.3, item 8).

### 6.2 Error Mapping

A central `@RestControllerAdvice` maps every error to ProblemDetail. Spring's default `400` for `@Valid` failures is overridden with `422` for endpoint request bodies.

| Status | When |
|---|---|
| `400` | Missing/invalid `X-Event-Type`; invalid UTF-8; invalid JSON, multiple root values or trailing data. |
| `401` | Missing or invalid API key. |
| `404` | Unknown `appId`, `messageId` or `endpointId` (including soft-deleted endpoints). |
| `413` | Body > 256 KB (by `Content-Length` or by streamed byte count). |
| `415` | `Content-Type` is not `application/json`, or `charset` is not UTF-8. |
| `422` | Endpoint validation: unparseable URL, scheme ≠ `https`, port ≠ 443, userinfo, fragment, IP-literal host, host not allowlisted, cap exceeded, duplicate canonical URL. |
| `429` | Dispatch capacity exhausted (§5.2). |

### 6.3 Applications (OQ-2 decision)

* `POST /apps`: `201 Created` (returns generated `id` with `app_` prefix and `name`).
* `GET /apps/{appId}`: `200 OK` or `404 Not Found`.

### 6.4 Endpoints

* `POST /apps/{appId}/endpoints`: `201 Created` (returns `id` and canonical `url`). Errors: `422` (§6.2).
* `GET`, `PATCH` and `DELETE` (soft delete) are supported. Non-existent or soft-deleted ID → `404`.
* `POST` and `PATCH` both run `canonicalizeAndValidate()` (§7.1) and store the canonical URL.

### 6.5 Messages (Ingest) & Delivery Logs

* `POST /apps/{appId}/messages`: `202 Accepted` with `{"id": "msg_<uuidv7>", "deliveryCount": <n>}`. Request handling follows §5.1.
  * **Event Type Transport (`X-Event-Type` header):** `eventType` is passed as the required HTTP header `X-Event-Type` (`^[a-zA-Z0-9\-_.]+$`, max 256 chars), while the HTTP body is the **raw JSON payload** itself.
    * *Rationale:* A JSON envelope (`{eventType, payload}`) would require parsing and re-serializing `payload`, which changes key order, number formatting and duplicate keys (§1.1 F3). A query parameter would leak event types into access logs and proxy caches. A dedicated header keeps the request body untouched.
  * **Rationale for 202:** Delivery is asynchronous in v0.1 (in-process executor) and in v0.2 (persistent queue), so the contract stays the same across versions.
  * **`deliveryCount`:** Known at commit time because fan-out runs inside the ingest transaction. Senders can alert on `0` to detect messages that reach no subscriber (e.g. all endpoints deleted).
* `GET /apps/{appId}/messages/{messageId}/deliveries`: `200 OK`. Each delivery has `status` (`PENDING`, `SUCCEEDED`, `FAILED`, `SKIPPED`, `ABANDONED`) and `attempts` (`attemptNumber`, `targetUrl`, `httpStatus`, `errorCode`, `responseBody`, `durationMs`, `attemptedAt`). Non-existent ID → `404`.
  * **Response body exposure (OQ-6 resolved):** `responseBody` (lossy preview) is returned to authenticated callers. Delivery targets are restricted to public IPs on `https:443` (§7), so returning it does not turn an allowlist mistake into a read of internal services.

### 6.6 Outgoing Delivery Request

* `POST` to the canonical endpoint URL.
* Headers: `Content-Type: application/json` (no `charset` parameter — ingest only accepts UTF-8), `webhook-id`, `webhook-timestamp` (Unix epoch seconds, equal to `attempted_at`), `User-Agent: iletka/0.1`.
* Body: the stored payload bytes, passed to OkHttp as `byte[]`.
* Only `2xx` counts as `SUCCEEDED`. `3xx`, `4xx` and `5xx` count as `FAILED`.

## 7. URL & SSRF Policy

### 7.0 Threat Model

* A third party controlling the DNS of an allowlisted subscriber domain, rebinding it to loopback, the Docker network or cloud metadata addresses.
* An endpoint owner returning hostile responses (huge or endless bodies, binary data).
* Operator misconfiguration or a leaked API key (defense in depth).

### 7.1 Single Parser & Canonical Form

* OkHttp's `HttpUrl` is the **only** URL parser, for validation, persistence and delivery. One function, `canonicalizeAndValidate()`, runs on `POST`, on `PATCH` and at delivery time.
* **Syntax rules** (violation → `422` at registration, `SSRF_BLOCKED` at delivery):
  * Scheme `http` or `https` at parse level; the policy in §7.2 then requires `https` (except §7.6).
  * No userinfo (`user:pass@`), no fragment.
  * The host must not be an IP literal. OkHttp does not call `Dns.lookup()` for IP-literal hosts, so the checks in §7.3 would be skipped.
* **Canonicalization:** `HttpUrl` lowercases the host, converts IDN to punycode and drops the default port; a trailing dot on the host is removed explicitly and the URL is rebuilt. This canonical string is what is stored in `endpoint.url` and `delivery_attempt.target_url` and what `uq_endpoint_app_url_active` compares.

### 7.2 Host & Port Policy

* Scheme `https`, port 443 only.
* The host must exactly match (no wildcards) an entry of the normalized `ILETKA_ALLOWED_HOSTS`.
* **Allowlist normalization at startup:** split on commas, trim, strip a trailing dot, pass each entry through `HttpUrl.Builder().host()` (lowercase + punycode). An empty entry, an invalid host or an entry containing a scheme, port or path → the application refuses to start.
* The policy is evaluated at delivery time as well: removing a host from the allowlist (and restarting) blocks existing endpoints for that host with `SSRF_BLOCKED`.

### 7.3 Delivery-Time Resolution (custom OkHttp `Dns`)

* Resolve the host; convert IPv4-mapped addresses (`::ffff:a.b.c.d`) to IPv4; extract the embedded IPv4 address from NAT64 (`64:ff9b::/96`) and 6to4 (`2002::/16`) addresses and check it as well.
* If **any** resolved address is in the deny list → `SSRF_BLOCKED`, no connection is made:

  | Family | Denied ranges |
  |---|---|
  | IPv4 | `0.0.0.0/8`, `10.0.0.0/8`, `100.64.0.0/10`, `127.0.0.0/8`, `169.254.0.0/16`, `172.16.0.0/12`, `192.168.0.0/16`, `224.0.0.0/4`, `255.255.255.255/32` |
  | IPv6 | `::/128`, `::1/128`, `fc00::/7`, `fe80::/10`, `ff00::/8` |

  Java's `isSiteLocalAddress()` matches the deprecated `fec0::/10`, not `fc00::/7`; ULA must be checked explicitly.
* Otherwise return **only the first validated address** to OkHttp. The connection is pinned to the checked IP (no rebinding window) and multiple A records cannot multiply the connect timeout.
* IP-literal detection uses a literal-only parser (e.g. Guava `InetAddresses.isInetAddress`), never `InetAddress.getByName` on untrusted strings.

### 7.4 OkHttp Client Configuration

* `followRedirects(false)`, `followSslRedirects(false)` — a `3xx` is recorded as `REDIRECT`.
* `retryOnConnectionFailure(false)` — no silent re-send of a `POST` on a stale pooled connection.
* `proxy(Proxy.NO_PROXY)` — JVM proxy settings would move target resolution to the proxy and bypass §7.3.
* `connectTimeout(2 s)`, `readTimeout(5 s)`, `callTimeout(7 s)`.
* One shared `OkHttpClient` instance.

### 7.5 Response Body Handling

* Never call `body.string()` or `body.bytes()`: both download the whole body first.
* Read with `body.byteStream().readNBytes(4097)`:
  * ≤ 4096 bytes: the body is fully consumed; `response.close()` returns the connection to the pool.
  * 4097 bytes: keep the first 4096, then `call.cancel()` and `response.close()` — the rest is never downloaded.
* Decode with `CodingErrorAction.REPLACE`, remove `U+0000` (PostgreSQL `TEXT` rejects it) and store the result as the lossy preview (§3.1). A hostile, binary or non-UTF-8 response therefore never makes the result transaction fail.

### 7.6 Exceptions

* **`local-demo` Spring profile:** allows exactly `http://demo-receiver:8081` (scheme, host and port all exact) and skips the private-IP check only for that target. All other rules stay in force. The profile logs a `WARN` line at startup.
  * Its safety comes from its narrowness, not from being a profile (it is still activated by an environment variable): if it were enabled in production by mistake, the only additional target would be a host that does not exist there.
  * `demo-receiver` runs on a separate `demo-net` Docker network that does not contain the database.
* **Tests:** A `@Profile("test")` bean replaces the target validator so that tests can use MockWebServer on `localhost`. There is no environment-variable switch that disables SSRF checks.

## 8. Deployment & Local Demo

### 8.1 Runtime Constraints

* Single instance only (§1.3).
* Deploys may make ingest unavailable for up to 60 s (§5.4).

### 8.2 Non-Local Deployment

* Behind a reverse proxy that terminates TLS and keeps request buffering enabled (nginx default `proxy_request_buffering on`).
* The proxy's body limit must be at least 256 KB (nginx `client_max_body_size 1m` recommended) so the application returns its own `413` ProblemDetail; if the proxy rejects larger bodies itself, its `413` response should also be `application/problem+json` (nginx `error_page 413`).
* Docker:
  * `ENTRYPOINT` in exec form; `stop_grace_period: 60s`.
  * Logging driver `json-file` with `max-size: 10m`, `max-file: 3`.
  * The app port is never published on `0.0.0.0` (`expose` behind a proxy, `127.0.0.1:8080:8080` locally). Docker-published ports bypass host firewalls such as `ufw`.

### 8.3 Local Demo

* **Commands:** `./scripts/init-env.sh` (generates a random key of at least 32 characters into `.env` if it does not exist), `docker compose up -d`, `./scripts/seed-demo.sh`.
* **Services:** `app` (profile `local-demo`, `127.0.0.1:8080`), `db`, `demo-receiver`. `demo-receiver` is a ~20-line Python `http.server` stub on `demo-net`:

  | Path | Behavior | Demonstrates |
  |---|---|---|
  | `/ok` | `200` | `SUCCEEDED` |
  | `/fail` | `500` | `FAILED` / `HTTP_ERROR` |
  | `/slow` | waits 10 s, then `200` | `FAILED` / `TIMEOUT` (exceeds both the 5 s read timeout and the 7 s cap) |
  | `/skipped` | never called (endpoint is disabled) | `SKIPPED` |
  | `/infinite` | `200` followed by an endless body | Used by tests only (§10) |

* **Seed:** `seed-demo.sh` creates everything through the public API, so domain rules (3-endpoint cap, URL validation) apply. There is no SQL seed and nothing in the production Flyway location.
  * Application `demo`: endpoints `/ok`, `/fail`, `/skipped` (disabled) — 3 endpoints, at the cap.
  * Application `demo-timeout`: endpoint `/slow`.
  * Distinct paths keep `uq_endpoint_app_url_active` satisfied. The script prints the generated application IDs and a sample `curl` command.
* The repository commits only `.env.example`.

## 9. Implementation Guardrails (Spring)

* `spring.jpa.open-in-view=false`; otherwise the request keeps a database connection for its whole lifetime.
* `@Transactional` methods live on a separate bean and are never called through `this` (self-invocation bypasses the transactional proxy).
* Dispatch never runs inside a transaction; a test asserts `TransactionSynchronizationManager.isActualTransactionActive() == false` in the worker.
* No transactional work in `@PostConstruct`: the transactional proxy is not applied yet.
* `byte[]` columns without `@Lob`: Hibernate maps `@Lob byte[]` on PostgreSQL to `oid` large objects, which `DELETE`/`TRUNCATE` do not remove.
* The cap lock and count are separate statements (§3.2). If JPA `@Lock` is used, verify in the SQL log that it emits `FOR NO KEY UPDATE`; otherwise use a native query.
* One shared `JsonFactory` and one shared `OkHttpClient`.
* Explicit executor sizing (§5.2).
* No `@RequestBody` for message ingest (§5.1).
* No `String.equals` for API key comparison (§6.1).

## 10. What If...?

| Scenario | v0.1 behavior | Verification |
|---|---|---|
| Subscriber doesn't respond for 30 s | `FAILED` / `TIMEOUT` after 5 s (7 s hard cap). Ingest is unaffected: `202` was already returned. | `demo-receiver /slow` (10 s) → `TIMEOUT`; ingest latency stays in milliseconds. |
| Subscriber returns `500` | `FAILED` / `HTTP_ERROR`, single attempt. | Receiver sees exactly 1 request (`retryOnConnectionFailure(false)`). |
| Subscriber returns `302` | `FAILED` / `REDIRECT`, redirect not followed. | No request reaches the redirect target. |
| Subscriber returns a huge or endless body | First 4096 bytes kept; call canceled; connection closed. | Separate Gradle test task / JVM; body generated lazily (`/infinite` or a streaming handler, never a pre-built buffer). Assert: server wrote < 16 MB, stored preview from exactly 4096 bytes, completes in < 1 s, no `OutOfMemoryError`, concurrently. |
| Response contains `0x00`, binary data or a multibyte character split at byte 4096 | `SUCCEEDED` (or the HTTP-status-based result); lossy preview stored. | One test per case; the result transaction commits. |
| Process crash or `SIGKILL` after ingest commit | Deliveries stay `PENDING`; the sweeper marks them `ABANDONED` within ~3 minutes. | Kill the app mid-dispatch; after restart the rows become `ABANDONED` with 0 attempts. |
| Normal deploy (`SIGTERM`) | Executor drains ≤ 45 s; within the 60 s `stop_grace_period`. | Shutdown test with 20 in-flight tasks; DataSource closes after the drain. |
| Endpoint is manually disabled | Delivery is marked `SKIPPED`. | **No** `delivery_attempt` row is created. |
| DNS rebinding / allowlisted host resolves to a private address | `FAILED` / `SSRF_BLOCKED`; no connection made. | Test `Dns` returning `127.0.0.1`, `10.x`, `::ffff:127.0.0.1`, `64:ff9b::7f00:1` → blocked. |
| Host removed from the allowlist after registration | `FAILED` / `SSRF_BLOCKED` at delivery. | Restart with a reduced allowlist; existing endpoint is blocked. |
| URL with userinfo, fragment, IP literal, `http`, or port ≠ 443 | `422` at registration. | One test per rule. |
| Same receiver registered with case / `:443` / trailing-dot variants | Canonicalized to one string → `422` duplicate. | Register `https://HOOKS.example.com:443/w` after `https://hooks.example.com/w` → `422`. |
| Two concurrent requests create the 3rd and 4th endpoint for the same app | `FOR NO KEY UPDATE` on `application`, then a separate count. One request succeeds (`201`), the other fails with `422`. | Concurrent test with 2 existing endpoints: one `201`, one `422`, exactly 3 endpoints in DB. |
| HTTP `2xx` succeeds, then the result transaction fails | Receiver already processed the request. DB stays `PENDING` with 0 attempts, then becomes `ABANDONED`. Never re-sent automatically. | Fault-injection test: DB throws on the result transaction after mock HTTP `200` → receiver got 1 request, row ends `ABANDONED` with 0 attempts. |
| Worker finishes after the sweeper marked the delivery `ABANDONED` | Conditional `UPDATE` changes 0 rows → rollback, no attempt row, `WARN` log with the HTTP outcome. | Test with a delayed worker and a forced sweep. |
| Body > 256 KB (with `Content-Length`, or chunked without it) | `413` ProblemDetail; at most 256 KB is held in memory. | Tests for both cases, including a 2 GB streamed body. |
| Non-UTF-8 `charset` / invalid UTF-8 bytes | `415` / `400`. | One test each. |
| Dispatch pool saturated (10 running + 10 queued) | `429` immediately; nothing is written. | Saturate with `/slow` endpoints; the 21st request gets `429`. |
| One app's endpoint blackholes under steady load | Workers saturate; every app receives `429` (accepted v0.1 limitation, §1.3). | Documented; operator disables the endpoint. |
| Application has no active endpoint | `202` with `deliveryCount: 0`. | Test. |
| Previous API key still in use during rotation | Requests succeed and are logged as `previous`. | Log assertion; remove the previous key only after its count stays at 0. |

## 11. Open Questions

* ~~**OQ-1 — Authentication:**~~ **Resolved (fail-closed):** One global `ILETKA_API_KEY` (≥ 32 characters, not the example value) plus an optional `ILETKA_API_KEY_PREVIOUS` for rotation; the app refuses to boot otherwise. There is no unauthenticated demo mode in v0.1.
* ~~**OQ-2 — Application Creation:**~~ **Resolved:** Minimal `POST /api/v1/apps` + `GET /api/v1/apps/{appId}` endpoints. Applications are a grouping only; full multi-tenant auth/ownership is deferred to later versions.
* **OQ-3 — Log Retention:** v0.1 has no automatic cleanup of `message` and `delivery_attempt` rows. Does v0.1 need a retention policy?
* **OQ-4 — Ping Event:** Should a ping event be sent on registration? Deferred to v0.3 with signing?
* ~~**OQ-5 — Endpoint deletion:**~~ **Resolved:** Soft delete (`endpoint.deleted_at = now()`) with `ON DELETE RESTRICT` on `delivery.endpoint_id`. Preserves delivery/attempt audit logs, frees the 3-endpoint slot immediately and excludes the endpoint from future fan-outs. Soft-deleted endpoints return `404` on subsequent `GET`/`PATCH`/`DELETE`.
* ~~**OQ-6 — Response Body Exposure:**~~ **Resolved:** `responseBody` is returned to authenticated callers, because delivery targets are restricted to public IPs on `https:443` (§7).
* **OQ-7 — Dispatch-time endpoint re-check:** With async dispatch, an endpoint can be disabled or deleted in the window between fan-out and dispatch (≤ ~42 s). Should the v0.1 worker re-check `disabled` / `deleted_at` and transition `PENDING → SKIPPED`, or deliver what was fanned out? Current design: no re-check; the transition is listed as v0.2.

## 12. v0.1 Delivery Plan

Deadline 2026-12-20: 15 development days + 3 buffer days.

| Days | Work |
|---|---|
| 1–2 | Project skeleton, PostgreSQL schema, API key filter (current key only, fail-closed), central error mapping (`@RestControllerAdvice`). |
| 3–4 | Application & Endpoint CRUD, 3-endpoint cap, soft delete. |
| 5–7 | Streaming body read, 256 KB limit, strict UTF-8, `JsonFactory` validation, `BYTEA` storage, fan-out (`eventTypes` matching, `deleted_at IS NULL`, direct `SKIPPED`); last: 2 GB streamed-body test. |
| 8 | `GET .../deliveries` and its `404` tests. |
| 9–11 | OkHttp client, custom `Dns`, URL canonicalization, SSRF policy and tests; last: NAT64/6to4 extraction. |
| 12–14 | Async dispatch, executor, semaphore, shutdown ordering, abandonment sweeper and tests; last: shutdown-ordering test. |
| 15 | Local demo: Docker Compose, Python `demo-receiver` stub, seed script, README. API key rotation (`ILETKA_API_KEY_PREVIOUS`, §6.1). |
| 16–18 | Buffer: integration tests and unexpected issues. |

### 12.1 Cut Line

Decided in advance, so that a slip is handled by a rule instead of a judgment call under deadline pressure.

**Checkpoints.** At the end of each block, check its exit criterion. Done means merged with its tests passing; code without passing tests is not done.

| End of day | Done means |
|---|---|
| 4 | Application & Endpoint CRUD, 3-endpoint cap (including the concurrent test), soft delete. |
| 8 | Ingest pipeline and `GET .../deliveries` with its `404` tests. |
| 11 | URL canonicalization, custom `Dns`, SSRF policy and its tests. |
| 14 | Async dispatch and the abandonment sweeper with their tests. |

**Trigger.** If a checkpoint is missed, estimate the unfinished work of that block in half-days; that is the slip. Cut not-yet-built items from the top of the list below until their estimates cover the slip. The 3 buffer days are not spent on slips found at a checkpoint: they are reserved for integration problems, which surface at the end.

**Rules.**

* Each cut item is the last task of its block, and API key rotation is built on day 15, so cutting an item still saves time when a checkpoint is missed. An item that is already built is kept (cutting it saves nothing); continue with the next one.
* A cut item moves to v0.2 (§1.2). The DESIGN.md sections named for it are updated before the code.
* If the whole list does not cover the slip, the next decision is the deadline, or a scope cut recorded in DESIGN.md as a design change. Never an item from *Never cut*.

**Cut order** (least valuable first; estimates cover code and tests, ≈ 2.5 days in total):

1. **API key rotation (`ILETKA_API_KEY_PREVIOUS`)**, ~0.5 day. One developer and one sender: changing the key is a coordinated restart with a short `401` window for that sender, not a migration across teams. Cutting it also removes a second key path from the auth filter. Fail-closed startup and constant-time comparison stay. *Update:* §1.1, §6.1, §10.
2. **NAT64 / 6to4 embedded-IPv4 extraction**, ~0.5 day. Fallback: add `64:ff9b::/96` and `2002::/16` to the IPv6 deny list and block them outright; the IPv4-mapped conversion stays. Only dropping the extraction would let `64:ff9b::7f00:1` through as a public address, so the fallback is required, not optional. Cost: receivers reachable only through NAT64 (IPv6-only hosts behind DNS64) are blocked, which is not a v0.1 deployment target; 6to4 is deprecated (RFC 7526). *Update:* §7.3.
3. **2 GB streamed-body test**, ~0.5 day. Keep the 300 KB chunked `413` test: it runs the same counting read loop that stops at byte 262,145. The 2 GB test only adds proof that memory stays bounded, and most of its cost is test infrastructure (a streaming client, a constrained heap). Without it, bounded memory rests on the §9 guardrail (no `@RequestBody`, no `readAllBytes()`) and on the reverse proxy body limit in non-local deployments (§8.2). *Update:* §10.
4. **Shutdown-ordering test**, ~1 day. Keep the configuration (`@DependsOn("dataSource")` and the §5.4 timeouts); drop the test that sends `SIGTERM` with 20 in-flight tasks. Ranked last because a wrong order fails silently on every deploy. Its failure mode is still safe: result writes fail and the deliveries end `ABANDONED` with no attempt row. The outcome is lost, but nothing is recorded wrongly or re-sent. *Update:* §5.4, §10.

**Never cut**, neither the behavior nor its core test (under pressure the test is what gets dropped first, and an untested control is an assumption):

* SSRF deny list, delivery-time validation and IP pinning (§7.3): the only defense against DNS rebinding to loopback, the Docker network or cloud metadata.
* OkHttp hardening: no redirects, no connection retries, no proxy (§7.4). A followed redirect bypasses the allowlist; a silent retry breaks at-most-once.
* 256 KB ingest limit, enforced while streaming (§5.1): bounded memory on the ingest path.
* 4096-byte response read (§7.5): otherwise a hostile subscriber can exhaust memory.
* Conditional status `UPDATE ... WHERE status = 'PENDING'` (§4.2): otherwise a late worker overwrites `ABANDONED` and the delivery log is wrong.
* `ABANDONED` sweeper (§5.5): otherwise a crash leaves deliveries `PENDING` forever.
* Fail-closed API key startup (§6.1): otherwise a missing key means an open API.

## Changelog
* **2026-12-02:** §12 rows 5–7, 9–11 and 12–14 now name their cut item as the block's last task; F11 renamed to "Signing Secret Rotation" to separate it from API key rotation (§6.1).
* **2026-12-02:** Added the v0.1 cut line (§12.1): block checkpoints, cut order, never-cut list. API key rotation moved from days 1–2 to day 15 so that it can still be cut.
* **2026-12-02:** Applied the v0.1 design review:
  * Dropped the public unauthenticated demo (`ILETKA_DEMO_MODE`, `app_demo`, `is_demo_receiver`, nightly reset) in favor of a local Docker Compose demo (§2.3, §8.3).
  * Replaced synchronous delivery with in-process async dispatch; added `ABANDONED` status, abandonment sweeper and shutdown budget (§4, §5).
  * Payload stored as `BYTEA`; corrected the HMAC rationale; added streaming ingest validation and `deliveryCount` (§1.1, §5.1, §6.5).
  * Consolidated the URL/SSRF policy: single `HttpUrl` parser, canonical URLs, `https:443` only, deny list, pinned IPs, OkHttp hardening, 4096-byte response read (§7).
  * Added key rotation, constant-time comparison and actuator limits (§6.1); `FOR NO KEY UPDATE` for the cap lock (§3.2).
  * Added known limitations (§1.3), implementation guardrails (§9), filled the What If verification column (§10), resolved OQ-6, added OQ-7 and the delivery plan (§12).
* **2026-12-01:** Added immutable `target_url` snapshot column to `delivery_attempt` (§3).
* **2026-12-01:** Expanded §4 Delivery State Machine (`stateDiagram-v2`, transition table with `v0.1` vs `(v0.2)` markers, direct `SKIPPED` rationale, terminal/forbidden transition guards, and post-HTTP DB failure scenario in §4 and §6).
* **2026-12-01:** Added §3 Domain Model (5-entity Mermaid `erDiagram`, column/immutability specs, cardinality & soft-delete policy resolving OQ-5, `TEXT[]` filter_types decision, uniqueness constraints and query-mapped indexes).
* **2026-12-01:** Fixed fail-open demo auth (explicit `ILETKA_DEMO_MODE=true` + fail-fast startup + per-endpoint policy), specified `X-Event-Type` header for raw payload preservation, corrected v0.1 idempotency story, restricted `responseBody` exposure and added OQ-6.
* **2026-12-01:** Restructured scope decisions, added What If section (including concurrent endpoint cap), added §2 Actors & User Stories, resolved OQ-1 and OQ-2, aligned §5 API contract.
