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
   * *As an event-sending developer, I want to publish a JSON event with an `eventType` and immediately receive a server-generated message ID, so that I can correlate my application logs with outgoing webhook deliveries.*
   * **Acceptance criteria:**
     * `POST /api/v1/apps/{appId}/messages` with `Content-Type: application/json` and valid JSON (≤ 256 KB) returns `202 Accepted` containing `id` (`msg_<uuidv7>`).
     * Invalid JSON returns `400`, payloads > 256 KB return `413`, and non-JSON `Content-Type` returns `415`, each as `application/problem+json`.

3. **Inspect delivery status and failure details**
   * *As an event-sending developer, I want to query the delivery log and attempt details for a published message, so that I can verify whether each subscriber succeeded, failed, or was skipped.*
   * **Acceptance criteria:**
     * `GET /api/v1/apps/{appId}/messages/{messageId}/deliveries` returns `200 OK` with each delivery's `status` (`SUCCEEDED`, `FAILED`, or `SKIPPED`) and `attempts` (HTTP status code, failure reason, and response body truncated to 4 KB).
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

1. **Deduplicate repeated deliveries via `webhook-id`**
   * *As an endpoint owner, I want every incoming webhook request to include a stable `webhook-id` and `webhook-timestamp` header, so that I can deduplicate repeated deliveries idempotently (from manual re-sends in v0.1 or retries in v0.2).*
   * **Acceptance criteria:**
     * Every outgoing request includes `webhook-id` (`msg_<uuidv7>`), `webhook-timestamp` (Unix epoch seconds), and `User-Agent: iletka/0.1`.
     * The raw JSON request body matches the ingested payload byte-for-byte.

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
*Evaluates `iletka` in a public demo environment with zero setup, bounded by strict safety guardrails.*

1. **Send a test event and inspect outcomes in under 2 minutes**
   * *As a demo visitor, I want to send a sample event to a pre-seeded demo application without creating an account or configuring API keys, so that I can observe `SUCCEEDED`, `FAILED`, and `SKIPPED` deliveries against internal demo receivers within 2 minutes.*
   * **Acceptance criteria:**
     * In demo mode (`ILETKA_API_KEY` unset), `POST /api/v1/apps/app_demo/messages` succeeds without an `Authorization` header and returns `202 Accepted` with `id` (`msg_<uuidv7>`).
     * `GET /api/v1/apps/app_demo/messages/{messageId}/deliveries` returns `200 OK` listing each demo receiver's delivery status and truncated response body (≤ 4 KB).

2. **Blocked from using the demo as an SSRF proxy or open relay**
   * *As a demo visitor, I want clear rejection feedback when I try to register a disallowed external or internal URL, so that I can see the SSRF and allowlist guardrails protecting the public demo (and cannot abuse it to hit arbitrary hosts).*
   * **Acceptance criteria:**
     * `POST /api/v1/apps/app_demo/endpoints` with any host outside the configured allowlist returns `422 Unprocessable Entity` (`application/problem+json`).
     * DNS rebinding to a disallowed IP at delivery time is blocked before connecting.

3. **Bounded by endpoint and payload limits on the shared demo**
   * *As a demo visitor, I want clear error responses when I exceed the 3-endpoint cap or 256 KB payload limit, so that one visitor cannot exhaust resources on the shared demo.*
   * **Acceptance criteria:**
     * Attempting to create a 4th endpoint on `app_demo` (including concurrently) returns `422 Unprocessable Entity` (`application/problem+json`).
     * Sending a payload > 256 KB to `POST /api/v1/apps/app_demo/messages` returns `413 Payload Too Large` (`application/problem+json`).

## 3. Domain Model
*(To be defined)*

## 4. Delivery State Machine
* **States:** `PENDING` → `SUCCEEDED` | `FAILED` | `SKIPPED`
* **Note on SKIPPED:** If an endpoint is manually disabled, the delivery status is set to `SKIPPED`, and **no** `delivery_attempt` record is created.

## 5. API Contract (v0.1)

* Base path `/api/v1`.
* Error bodies use RFC 9457 ProblemDetail (`application/problem+json`).
* **Authentication (OQ-1 decision):** Optional static Bearer token via `ILETKA_API_KEY`. When set, all `/api/v1/**` endpoints require `Authorization: Bearer <token>` (missing/invalid → `401 Unauthorized` ProblemDetail). When unset (demo mode), `/api/v1/**` is open and protected by the strict URL allowlist, 3-endpoint cap, 256 KB payload cap, and nightly reset.

### 5.1 Applications (OQ-2 decision)
* `POST /apps`: `201 Created` (returns generated `id` with `app_` prefix and `name`).
* `GET /apps/{appId}`: `200 OK` or `404 Not Found`.
* A pre-seeded demo application (`app_demo`) is created on startup/migration so demo visitors can send events immediately without creating an app first.

### 5.2 Endpoints
* `POST /apps/{appId}/endpoints`: `201 Created` (returns ID). Errors: `422` (Limit exceeded, invalid URL, unallowed host).
* `GET`, `PATCH`, `DELETE` operations supported. Non-existent ID → `404`.

### 5.3 Messages (Ingest) & Delivery Logs
* `POST /apps/{appId}/messages`: `202 Accepted` (returns generated `id`).
  * **Rationale for 202:** Although v0.1 processes deliveries synchronously (taking up to ~21s if receivers timeout), we return `202 Accepted` to maintain the exact API contract for v0.2, where the ingest process will become fully asynchronous.
  * Errors: `400` (Invalid JSON), `413` (> 256 KB limit), `415` (Not JSON).
* `GET /apps/{appId}/messages/{messageId}/deliveries`: `200 OK` (returns deliveries with `status` and `attempts`, including HTTP status code, failure reason, and response body truncated to 4 KB). Non-existent ID → `404`.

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

## 7. Open Questions

* ~~**OQ-1 — Authentication:**~~ **Resolved:** Optional static Bearer token via `ILETKA_API_KEY`. When set, `/api/v1/**` requires `Authorization: Bearer <token>` (`401` on failure). When unset (demo mode), the API is open and bounded by the strict URL allowlist, 3-endpoint cap, 256 KB payload cap, and nightly reset.
* ~~**OQ-2 — Application Creation:**~~ **Resolved:** Minimal `POST /api/v1/apps` + `GET /api/v1/apps/{appId}` endpoints for developers, plus a pre-seeded `app_demo` application on startup/migration for demo visitors. Full multi-tenant auth/ownership is deferred to later versions.
* **OQ-3 — Log Retention:** GitHub keeps 3 days. Demo data is already reset nightly. Does v0.1 need a separate retention policy?
* **OQ-4 — Ping Event:** Should a ping event be sent on registration? Deferred to v0.3 with signing?
* **OQ-5 — Endpoint deletion:** Can an endpoint with `PENDING` deliveries be deleted? Soft delete or cascade?

## Changelog
* **2026-12-01:** Restructured scope decisions, added What If section (including concurrent endpoint cap), added §2 Actors & User Stories, resolved OQ-1 and OQ-2, aligned §5 API contract.