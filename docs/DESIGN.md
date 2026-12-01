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
*(To be defined in the next task)*

## 3. Domain Model
*(To be defined)*

## 4. Delivery State Machine
* **States:** `PENDING` → `SUCCEEDED` | `FAILED` | `SKIPPED`
* **Note on SKIPPED:** If an endpoint is manually disabled, the delivery status is set to `SKIPPED`, and **no** `delivery_attempt` record is created.

## 5. API Contract (v0.1)

* Base path `/api/v1`.
* Error bodies use RFC 9457 ProblemDetail (`application/problem+json`).

### 5.1 Endpoints
* `POST /apps/{appId}/endpoints`: `201 Created` (returns ID). Errors: `422` (Limit exceeded, invalid URL, unallowed host).
* `GET`, `PATCH`, `DELETE` operations supported. Non-existent ID → `404`.

### 5.2 Messages (Ingest)
* `POST /apps/{appId}/messages`: `202 Accepted` (returns generated `id`).
  * **Rationale for 202:** Although v0.1 processes deliveries synchronously (taking up to ~21s if receivers timeout), we return `202 Accepted` to maintain the exact API contract for v0.2, where the ingest process will become fully asynchronous.
  * Errors: `400` (Invalid JSON), `413` (> 256 KB limit), `415` (Not JSON).

### 5.3 Outgoing Delivery Request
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

## 7. Open Questions

* **OQ-1 — Authentication:** If the ingest API is protected by a static Bearer token in an environment variable, how does a public demo visitor send events? Should the demo ingest be completely open (since deliveries are locked to our allowlist)?
* **OQ-2 — Application Creation:** How is the application entity created in v0.1 without full auth?
* **OQ-3 — Log Retention:** GitHub keeps 3 days. Demo data is already reset nightly. Does v0.1 need a separate retention policy?
* **OQ-4 — Ping Event:** Should a ping event be sent on registration? Deferred to v0.3 with signing?
* **OQ-5 — Endpoint deletion:** Can an endpoint with `PENDING` deliveries be deleted? Soft delete or cascade?

## Changelog
* **2026-12-01:** Restructured scope decisions, added What If section, clarified SSRF constraints and 202 rationale.