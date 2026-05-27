# Scenario Patterns — External Integrations

This file contains Gherkin patterns for common behaviors when integrating with external services: availability, unexpected responses, retries/circuit breakers, webhooks, authentication, and data consistency.

---

## External service availability

```gherkin
Scenario: External service is unavailable
  Given the [service-name] external service is down or unreachable
  When the user performs [action that depends on the service]
  Then a friendly error message is shown to the user
  And the system does not enter an inconsistent state
  And the error is recorded in system logs

Scenario: External call times out
  Given the external service does not respond within the configured timeout
  When the integration call is attempted
  Then the system enforces the defined timeout policy
  And the user is notified with an appropriate (non-technical) message

Scenario: External service recovers after failure
  Given the external service was down and becomes available again
  When the system automatically retries the previously failed operation
  Then the operation completes successfully
  And the user receives confirmation of the final result
```

---

## Unexpected responses

```gherkin
Scenario: External service returns an unexpected response format
  Given the external service changed the response structure
  When the system processes the integration response
  Then the error is caught and logged without leaking an unhandled exception
  And the user sees a generic error message without internal details

Scenario: External service returns 5xx error
  Given the external service returns 503 Service Unavailable (or another 5xx)
  When the system receives this response
  Then the configured retry logic with exponential backoff is applied
  And if all retries fail, a fallback flow is triggered

Scenario: External service returns invalid or corrupted data
  Given the external service returns data that fails schema validation
  When the system attempts to process the response
  Then the invalid data is rejected without impacting existing data
  And an alert is raised for the operations team
```

---

## Retries and circuit breaker

```gherkin
Scenario: Automatic retries with backoff
  Given the first call to the external service fails with a transient error
  When the system applies the retry policy
  Then retries occur with incremental waits (e.g. 1s, 2s, 4s)
  And the system does not exceed the configured maximum of [N] retries

Scenario: Circuit breaker opens after consecutive failures
  Given the external service has failed [N] consecutive times
  When the circuit breaker detects the failure threshold
  Then the circuit breaker opens and temporarily rejects calls
  And incoming requests receive a configured fallback response without waiting for timeouts

Scenario: Circuit breaker half-open state
  Given the circuit breaker is open and the wait time has elapsed
  When a new request arrives
  Then a probe request is allowed through to the external service
  And if the probe succeeds the circuit breaker closes; if it fails it remains open
```

---

## Webhooks and inbound events

```gherkin
Scenario: Webhook received with valid signature
  Given the external service sends a webhook with a correct HMAC signature
  When the system validates the payload signature
  Then the event is processed and the corresponding action is taken
  And the system returns HTTP 200 to the external service

Scenario: Webhook received with invalid signature (possible tampering)
  Given a webhook is received with a signature that does not match
  When the system validates the signature
  Then the event is rejected and not processed
  And the system returns HTTP 401 and logs the security incident

Scenario: Out-of-order webhook delivery (late event)
  Given event B has already been processed
  When event A arrives later, but A should have arrived before B
  Then the system detects the ordering issue
  And idempotency or ordering logic is applied to avoid inconsistent state
```

---

## Authentication with external services

```gherkin
Scenario: External service access token expired
  Given the API token for the external service has expired
  When the system attempts to call the service
  Then the system refreshes the token automatically
  And retries the original operation without user intervention

Scenario: External service credentials revoked
  Given the integration credentials were revoked by the external provider
  When the system attempts to authenticate
  Then the authentication error is captured
  And a high-priority alert is raised for the operations team
  And the user sees an appropriate message without credential details
```

---

## Data consistency and at-least-once delivery

```gherkin
Scenario: Operation completed locally but failed on external service
  Given the system completed the local operation in its database
  And synchronization with the external service failed
  When the system detects the inconsistency
  Then the operation is queued for retry synchronization
  And the local state is marked as "pending synchronization"

Scenario: Duplicate data from replayed event
  Given the external service re-sends an event that has already been processed (at-least-once delivery)
  When the system receives the duplicate event
  Then it detects the duplicate using the event's unique ID
  And ignores it without re-executing business logic
```

---

## Notes
- Prefer explicit, observable assertions in `Then` steps (HTTP codes, messages, persisted state).
- Include monitoring and alerts for production-facing failures and retries.
- Document required mocks and test harnesses for QA to simulate outages, corrupted responses, and retries.
