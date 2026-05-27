# Scenario Patterns — APIs / Backend

## Writing conventions for APIs

For API contexts, adapt the Gherkin steps as follows:
- **Given**: system state, existing data, authentication
- **When**: HTTP method + endpoint + payload/parameters
- **Then**: HTTP status code + response structure + side effects

---

## Authentication and authorization

```gherkin
Scenario: Request without authentication token
  Given no token is included in the request headers
  When a request is made to a protected endpoint
  Then the response returns HTTP 401
  And the response body contains the appropriate error message

Scenario: Request with invalid or expired token
  Given an invalid or expired JWT is provided in the Authorization header
  When a request is made to any protected endpoint
  Then the response returns HTTP 401
  And no internal system details are exposed in the error

Scenario: Access resource belonging to another user
  Given User A is authenticated
  And there exists a resource owned by User B
  When User A requests GET /api/resources/{user_B_id}
  Then the response returns HTTP 403
  And the resource belonging to User B is not returned
```

## CRUD — Basic operations

```gherkin
Scenario: Create resource with valid payload
  Given the user has permission to create the resource
  When POST /api/[resource] is called with a complete, valid payload
  Then the response returns HTTP 201
  And the response body contains the created resource with its generated ID
  And the resource is persisted and retrievable via GET

Scenario: Create resource with missing required field
  Given the user has permission to create the resource
  When POST /api/[resource] is called without the "[required field]"
  Then the response returns HTTP 400 or 422
  And the response body indicates which field is missing

Scenario: Update non-existent resource
  Given no resource exists with ID "999999"
  When PUT /api/[resource]/999999 is called with a valid payload
  Then the response returns HTTP 404
  And the response body contains a descriptive error message

Scenario: Delete resource with active dependencies
  Given a resource exists with related active records
  When DELETE /api/[resource]/{id} is called
  Then the response returns HTTP 409 or 422
  And the response body explains why deletion is not allowed
```

## Pagination and filters

```gherkin
Scenario: List resources with default pagination
  Given more than 100 records exist in the system
  When GET /api/[resource] is called without pagination parameters
  Then the response returns HTTP 200
  And the body contains up to [N] records (default page size)
  And the response includes pagination metadata (total, page, next)

Scenario: Request page out of range
  Given 50 total records exist with pages of 10 items each
  When GET /api/[resource]?page=10 is called
  Then the response returns HTTP 200
  And the results array is empty

Scenario: Filter by unknown field
  When GET /api/[resource]?invalid_field=value is called
  Then the response returns HTTP 400
  And the response body indicates the filter parameter is invalid
```

## Business validations

```gherkin
Scenario: Create resource with a field value outside allowed range
  When POST /api/[resource] is called with [field] = [out-of-range value]
  Then the response returns HTTP 422
  And the response body specifies the permitted values for that field

Scenario: Operation on resource in incorrect state
  Given the resource is in state "[current_state]"
  When attempting action "[action]" which requires state "[required_state]"
  Then the response returns HTTP 409
  And the response body explains the invalid state transition
```

## Performance and limits

```gherkin
Scenario: Rate limiting exceeded
  Given the client has made [N] requests in the last minute
  When they make one additional request
  Then the response returns HTTP 429
  And the `Retry-After` header indicates when to retry

Scenario: Payload too large
  When a request is sent with a body larger than [N] MB
  Then the response returns HTTP 413
  And the request is not processed

Scenario: Timeout on long-running operation
  Given the requested operation exceeds the maximum processing time
  When the server cannot complete it within the defined limit
  Then the response returns HTTP 504 or 408
  And the resource state remains consistent (no partial changes)
```

## Parameterized scenarios (Scenario Outline)

Use `Scenario Outline` for data-driven API tests — HTTP status codes, field validation, multiple roles:

```gherkin
Scenario Outline: Reject requests with missing required fields
  Given the user has permission to create the resource
  When POST /api/[resource] is called without the "<missing_field>" field
  Then the response returns HTTP <status_code>
  And the response body identifies "<missing_field>" as the missing field

  Examples:
    | missing_field | status_code |
    | name          | 422         |
    | email         | 422         |
    | role          | 422         |

Scenario Outline: Enforce role-based access control on the endpoint
  Given a request authenticated with role "<role>"
  When <method> /api/[resource] is called
  Then the response returns HTTP <expected_status>

  Examples:
    | role    | method | expected_status |
    | admin   | GET    | 200             |
    | editor  | GET    | 200             |
    | viewer  | GET    | 200             |
    | viewer  | DELETE | 403             |
    | editor  | DELETE | 403             |
    | guest   | GET    | 401             |
```

---

## Idempotency and concurrency

```gherkin
Scenario: Duplicate request with the same Idempotency-Key
  Given a POST request was successfully processed with Idempotency-Key "abc123"
  When the same request is resent with the same Idempotency-Key
  Then the response returns HTTP 200 with the original result
  And the resource is not created again

Scenario: Concurrent update with ETag
  Given the client holds a version of the resource with ETag "v1"
  And another client updated the resource (now "v2")
  When the first client attempts to update using If-Match: "v1"
  Then the response returns HTTP 412
  And the client must refresh the resource before retrying
```
