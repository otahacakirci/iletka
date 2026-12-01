# iletka — Design Doc v0.1

## 1. Scope

### 1.1 In scope (v0.1)
* **Endpoint Registration:** Subscription CRUD operations, limited to 3 endpoints per application.
* **Event Types & Filtering:** Simple string-based filtering. An empty filter list receives all events.
* **Payload Format & Event ID:** Raw JSON payloads with a server-generated chronological ID (`msg_` prefix).
* **Synchronous Delivery:** Sequential HTTP delivery with strict timeouts.
* **Delivery Logs:** Recording of delivery states and individual HTTP attempts.
* **Security (Allowlist):** Strict URL allowlisting to prevent SSRF vulnerabilities in the public v0.1 release.

### 1.2 Out of scope (later versions)
* **Retries & Asynchronous Dispatch:** Deferred to v0.2.
* **Manual Redelivery:** Deferred to v0.2.
* **Signing & Replay Protection:** Deferred to v0.3.
* **Automatic Endpoint Disabling:** Deferred to v0.3 (circuit breaker).
* **Ordering Guarantees:** Deferred to v0.5 (explicitly documented as non-guaranteed in v0.1).
* **Secret Rotation:** Deferred to later versions.

## 2. Actors & User Stories
*(To be defined in the next task)*

## 3. Domain Model
*(To be defined)*

## 4. Delivery State Machine
* **States:** `PENDING` → `SUCCEEDED` | `FAILED` | `SKIPPED`

## 5. API Contract (v0.1)
*(To be fully defined. Highlights included in Section 6)*

## 6. v0.1 Scope Decisions (December 20, 2026)

### 6.1 Endpoint Registration
* **Decision:** Yes (Subscription CRUD).
* **Rationale:** Without a destination URL, nothing can be tested. We are aligning with the `App → Endpoint` hierarchy. GitHub's "ping on creation" is deferred because it provides the most value when combined with signature verification (v0.3).
* **Metrics & Tests:**
  * `POST /api/v1/apps/{appId}/endpoints` → `201 Created` (returns ID in body).
  * `GET`, `PATCH`, `DELETE` operations implemented. Non-existent ID → `404`.
  * **Limits:** Max 3 endpoints per application to limit worst-case latency during synchronous delivery. Exceeding limit → `422`.
  * **URL Rules:** Max 2048 characters. Must match the allowed host list (see §6.12). Invalid URL → `422`.
  * Errors returned in RFC 9457 `ProblemDetail` format (`application/problem+json`).

### 6.2 Event Types & Filtering
* **Decision:** Yes (Simple version).
* **Rationale:** Filtering is the core of pub/sub. We adopt the Svix model: an empty `filterTypes` list means the endpoint receives all events. No JSONSchema validation; the focus of v0.1 is solely on delivery.
* **Metrics & Tests:**
  * Regex validation: `^[a-zA-Z0-9\-_.]+$`, max 256 characters. Invalid format → `422`.
  * Integration tests: Endpoint with `["user.signup"]` receives only that event. Endpoint with `[]` receives everything.

### 6.3 Payload Format & Event ID
* **Decision:** Yes.
* **Rationale:** The payload is stored exactly as received (raw text, not JSONB) to ensure byte-for-byte equality for HMAC calculation in v0.3. The server generates the ID.
* **Metrics & Tests:**
  * `POST /api/v1/apps/{appId}/messages` → `202 Accepted`, returning the generated ID.
  * Invalid JSON → `400`. Payload > 256 KB → `413`. `Content-Type` other than `application/json` → `415`.
  * **ID Format:** UUIDv7 or ULID (using a library) prefixed with `msg_`.
  * **Headers:** Outgoing requests will include `webhook-id`, `webhook-timestamp` (Unix epoch seconds), and `User-Agent: iletka/0.1`.

### 6.4 Signing
* **Decision:** No (Deferred to v0.3).
* **Rationale:** Requires holistic design alongside secret generation and at-rest encryption. In v0.1, we only deliver to our own test receivers, making this an acceptable risk. The README must explicitly warn: "v0.1 deliveries are unsigned."

### 6.5 Timeout
* **Decision:** Yes.
* **Rationale:** Mandatory for synchronous delivery so unresponsive receivers do not lock the ingest API. HTTP calls must be made outside the database transaction to prevent connection pool exhaustion.
* **Metrics & Tests:**
  * **2 seconds** connect timeout, **5 seconds** read timeout.
  * Worst-case ingest delay: 3 endpoints × 7s = 21s (acceptable for v0.1 sequential delivery).
  * Only `2xx` = `SUCCEEDED`. `3xx`, `4xx`, `5xx` = `FAILED`.
  * **Redirects are explicitly disabled** in the HTTP client (e.g., `setRedirectsEnabled(false)`).

### 6.6 Retry Schedule
* **Decision:** No (Deferred to v0.2).
* **Rationale:** Requires an asynchronous dispatcher and backoff logic. However, the database schema will split `delivery` and `delivery_attempt` in v0.1 to prepare for one-to-many relationships in v0.2 without requiring migrations. `Retry-After` headers are ignored.

### 6.7 Manual Redelivery
* **Decision:** No (Deferred to v0.2).

### 6.8 Delivery Logs
* **Decision:** Yes.
* **Rationale:** Crucial for debugging and demo scenarios.
* **Metrics & Tests:**
  * Every delivery yields exactly one `delivery_attempt` row.
  * Fields: Timestamp, duration (ms), HTTP status code, error class (`TIMEOUT`, `CONNECTION`, `TLS`, `REDIRECT`, `HTTP_ERROR`).
  * The response body read is truncated at **4 KB** to protect memory.

### 6.9 Disabling Failing Endpoints
* **Decision:** Partially.
* **Rationale:** Manual toggling (`disabled: true`) is supported via CRUD. Auto-disabling is deferred since it requires a failure history (which requires retries).
* **Metrics & Tests:** 0 requests sent to disabled endpoints. A delivery log is created with the `SKIPPED` state to aid debugging.

### 6.10 Ordering Guarantee
* **Decision:** No (Deferred to v0.5).
* **Rationale:** Documented explicitly as "not guaranteed." Clients should rely on `webhook-timestamp` and the event ID for idempotency rather than arrival order.

### 6.11 Secret Rotation
* **Decision:** No (Deferred).
* **Rationale:** Irrelevant without signing. Will follow a multi-signature overlapping window approach (Stripe/Standard Webhooks model) when implemented.

### 6.12 v0.1 Public Surface (Allowlist)
* **Decision:** Yes.
* **Rationale:** Since v0.1 will be deployed publicly without rate limiting or API keys (coming in February), an environment-variable-driven host allowlist is strictly required to prevent the service from becoming an open SSRF proxy.
* **Metrics & Tests:**
  * Requests to non-allowlisted hosts → `422`.
  * Explicit tests blocking `localhost`, private IP ranges, and `169.254.169.254` (metadata servers) → `422`.

## 7. Open Questions
* **All critical v0.1 questions resolved:**
  1. **Sync Delivery:** Sequential (max 3 endpoints caps delay at ~21s).
  2. **Ingest Return Code:** `202 Accepted` to maintain the API contract when moving to async in v0.2.
  3. **Envelope:** Raw payload format adopted.
  4. **Auth:** Static Bearer token via environment variable for v0.1.
  5. **ID Gen:** Time-sorted UUIDv7/ULID library.
  6. **Disabled Log State:** Set to `SKIPPED`.
  7. **Retention:** Not required for v0.1 (demo DB resets nightly).

## Changelog
* **2026-12-01:** Initial v0.1 scope definitions, metrics, and limitations established.