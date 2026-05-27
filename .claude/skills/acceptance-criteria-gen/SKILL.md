---
name: acceptance-criteria-gen
version: "2.0"
description: >
  Generate acceptance criteria in Gherkin format (Given/When/Then) from user stories.
  Use this whenever the user provides a story in the format "As a [role], I want [action], so that [benefit]"
  and needs acceptance criteria, test scenarios, or done criteria. Also apply when the user mentions phrases
  like "define ACs", "acceptance criteria", "Gherkin scenarios", "test cases for this story",
  "what should this user story test", "test coverage for this ticket", "missing ACs",
  "refine this story", "ticket without acceptance criteria", or "done criteria".
  Works for any type of application: Web, APIs/Backend, Mobile, and systems with external integrations.
argument-hint: 'Provide a user story in As a [role], I want [action], so that [benefit] format. Optionally append the desired output format: Gherkin (default), Rule-Oriented, Checklist, or Decision Table.'
---

# Acceptance Criteria Generator

Generate complete acceptance criteria in Gherkin format for user stories, covering happy paths,
edge cases, negative scenarios, and boundary conditions based on the type of system involved.

## Expected Input

Standard user story format:
```
As a [role], I want [action], so that [benefit].
[Optional additional context: business rules, technical constraints, team notes]
```

If the input is incomplete or ambiguous, **ask for clarifications before generating** (see Clarifications section).

## Generation Process

### Pre-step: Format Selection

Check if the user explicitly named a format in their request. If they did, use it. If not, ask once before generating:

> Which format would you like?
> 1. **Gherkin** *(default)* — Given/When/Then BDD scenarios; best for teams using Cucumber, Behave, or SpecFlow
> 2. **Rule-Oriented** — Bulleted business rules and constraints; best for technical specs or backend-heavy stories
> 3. **Checklist** — "Verify that…" / "Must…" condition statements; best for straightforward stories and sprint reviews
> 4. **Decision Table** — Grid mapping inputs/conditions to outcomes; best for role-based behavior, pricing tiers, or conditional logic
>
> You can also request a **hybrid** (e.g., "Gherkin for the happy path, Decision Table for the role-permissions section").

If the user says nothing about format and the story strongly suggests one over Gherkin (e.g., a story that is purely a set of validation rules → Rule-Oriented; a story about role-based access with many condition combinations → Decision Table), suggest the best fit and confirm before generating.

The selected format applies to all scenario content. The **Definition of Done** and **Notes for the QA Team** sections are always generated in the same structured form regardless of format.

---

### 0. Story Quality Check

Before anything else, verify the story meets the minimum bar:

| Check | Bad example | Good example |
|---|---|---|
| Role is specific | "As a user" | "As a registered user with admin rights" |
| Action is bounded (one thing) | "I want to manage reports" | "I want to export a report as PDF" |
| Benefit explains value | "so that it works" | "so that I can share results with stakeholders" |

If **two or more** checks fail, flag the issues in a one-sentence note at the top of the output and document your inferred assumptions in the "Notes for the QA Team" section. If the story has "and" in the action (e.g., "I want to view **and** download reports"), flag it as a candidate for splitting:

> ⚠️ **Story splitting candidate:** This story covers two distinct actions. Consider splitting into separate tickets for better traceability.

If only one check partially fails, proceed and document the assumption.

### 1. Analyze the story

Extract these elements:
- **Role**: Who performs the action? Does the role have special permissions?
- **Action**: What does the user do? Which system responds?
- **Benefit**: What value is achieved? This helps define when the feature is "good enough"
- **System type(s) involved**: Web frontend, API/Backend, Mobile, External integration — a story can span multiple
- **Implicit business rules**: Validations, constraints, alternate flows implied by the story

### 2. Load reference patterns

**This step is mandatory.** For every system type detected in step 1, read the corresponding reference file before writing any scenario:

- **Web frontend** → [references/web-patterns.md](./references/web-patterns.md)
- **APIs / Backend** → [references/api-patterns.md](./references/api-patterns.md)
- **Mobile** → [references/mobile-patterns.md](./references/mobile-patterns.md)
- **External integrations** → [references/integration-patterns.md](./references/integration-patterns.md)

If the story spans multiple system types, read all relevant files.

### 3. Identify scenario categories

Always consider these categories. Use the density guide in step 4 to calibrate output volume.

| Category | Description | Priority |
|---|---|---|
| Happy path | Main successful flow with valid data | High |
| Input validations | Empty fields, wrong formats, invalid lengths | High |
| Permissions and roles | Unauthorized access, expired sessions | High |
| Security | Auth bypass, privilege escalation, injection, IDOR | High (any story involving user data or permissions) |
| Edge cases | Boundary values, extreme inputs, special conditions | Medium |
| Concurrency / state | Double submit, inconsistent status | Medium |
| External integration | Timeout, service down, unexpected response | As applicable |
| Mobile-specific | Orientation, slow network, app backgrounded | As applicable |

### 4. Scenario density targets

Use these as a floor — generate more if the story warrants it:

| Story type | Minimum scenarios |
|---|---|
| Simple CRUD (create/read/update/delete) | 5–8 |
| Auth / permissions story | 8–12 |
| Form submission (web or mobile) | 6–10 |
| External integration story | 6–10 |
| Multi-system story (2+ system types) | 10–15 |

### 5. Generate scenarios in the selected format

See **Output Formats** for the full template and writing rules of each format. Quick reference:

| Format | Best for | Key constraint |
|---|---|---|
| Gherkin | BDD workflows, multi-step user journeys | One `When` per scenario; `Given` = state not action |
| Rule-Oriented | Validation specs, backend constraints, business rules | Each bullet is one atomic, testable rule |
| Checklist | Simple stories, sprint review demos, quick dev reference | Every item starts with "Verify that…" or "Must…" |
| Decision Table | Role-based logic, pricing tiers, state machines | Every combination in the table must be intentional |

For **hybrid** output, apply each format only to the section(s) where it was requested. Label clearly with the format name.

---

**Gherkin writing rules** (applies when format = Gherkin or hybrid includes Gherkin):

Follow these writing rules:

**Individual scenario structure:**
```gherkin
Scenario: [Descriptive name in active voice]
  Given [initial system state or precondition]
  And [additional precondition if needed]
  When [user action or event]
  Then [observable expected outcome]
  And [additional outcome if needed]
```

**Parameterized scenarios (Scenario Outline):**
When a scenario varies only by input data — multiple formats, boundary values, or roles — use `Scenario Outline` with an `Examples:` table instead of writing N nearly identical scenarios:

```gherkin
Scenario Outline: Reject invalid email formats at registration
  Given the registration form is open
  When the user enters "<email>" in the email field and submits
  Then the validation error "<error_message>" is shown
  And the form is not submitted

  Examples:
    | email              | error_message                        |
    | plaintext          | Must be a valid email address        |
    | missing@           | Must be a valid email address        |
    | @nodomain.com      | Must be a valid email address        |
    | toolong@<256chars> | Email must be 255 characters or less |
```

Use `Scenario Outline` when: ≥3 scenarios share the same structure with only data changing. Keep individual `Scenario` blocks for flows that differ in structure, not just data.

**Style rules:**
- Scenario names must be self-explanatory without reading the body
- `Given` describes state, not actions. ❌ "Given the user logs in" → ✅ "Given the user is authenticated"
- `When` should be ONE main action
- `Then` must be verifiable and observable (not internal system details)
- Use `And` to chain steps of the same type; never mix step types under one keyword
- Avoid implementation details (database IDs, CSS selectors, class names)

**For APIs/Backend, adapt language:**
```gherkin
Scenario: Create resource with valid data
  Given a valid authentication token with role "admin"
  When a POST request is sent to "/api/v1/users" with a valid payload
  Then the response has HTTP status 201
  And the response body contains the created resource with an assigned ID
  And the resource is persisted in the database
```

**For Mobile, include device context when relevant:**
```gherkin
Scenario: Submit form with intermittent connectivity
  Given the user has completed the form
  And the device loses internet connectivity
  When the user attempts to submit the form
  Then an offline error message is displayed
  And the form data is preserved for retry
```

**For multi-system stories**, group scenarios by system boundary using sub-headers within each section, or annotate with tags (`@web`, `@api`, `@mobile`):
```gherkin
# --- Web layer ---
Scenario: Show inline error on invalid input (client-side)
  ...

# --- API layer ---
Scenario: Reject malformed payload at the endpoint
  ...
```

### 6. Cross-cutting security scenarios

For **any story involving user data, permissions, or authentication**, always include at least one scenario from each applicable category below — regardless of system type:

```gherkin
# Auth bypass
Scenario: Access protected resource without authentication
  Given no authentication token is present
  When the user attempts to access [protected resource]
  Then the system returns an unauthorized error
  And no resource data is exposed

# Privilege escalation / IDOR
Scenario: Access another user's resource
  Given User A is authenticated
  And a resource exists that belongs to User B
  When User A attempts to access User B's resource directly
  Then the request is denied
  And User B's data is not returned

# Injection (web/API)
Scenario: Submit input containing script injection attempt
  Given the [context] form accepts free text
  When the user submits input containing "<script>alert('xss')</script>"
  Then the content is stored or rendered as plain text
  And no script is executed
```

## Output Formats

The Definition of Done and Notes for the QA Team sections are **always** included at the bottom, regardless of format selected.

---

### Format 1: Gherkin (default)

```
## Acceptance Criteria
### Story: [user story title]

**Format:** Gherkin | **Scenarios covered:** [number] | **System type:** [Web / API / Mobile / Integration]

---

### ✅ Happy Path
[Given/When/Then scenarios]

---

### ⚠️ Validations
[Input validation and business rule scenarios]

---

### 🚫 Negative Flows and Errors
[Error, denied access, and external failure scenarios]

---

### 🔒 Security
[Auth bypass, privilege escalation, injection, IDOR — omit only if no auth or user data]

---

### 🔲 Edge Cases
[Boundary values, concurrency, special state scenarios]

---

### ✔️ Definition of Done
- [ ] [Observable outcome derived from the benefit]
- [ ] [Business rule or constraint, verifiable yes/no]
- [ ] All scenarios in this AC set pass in the target environment
- [ ] No regressions in [related feature, if applicable]

---

### 📋 Notes for the QA Team
1. **Test data**: What must exist before testing?
2. **Environment / mocks**: External services to mock? Feature flags?
3. **Assumptions**: What was inferred rather than stated?
4. **Open questions**: What needs PO/author confirmation?
```

---

### Format 2: Rule-Oriented (Bullet Lists)

Focuses on business logic, constraints, and validation rules as atomic, testable statements. Use this when the story is primarily about "what the system must enforce" rather than "how a user flows through it."

**Writing rules:**
- Each bullet is one atomic, independently testable rule
- Write in present tense: "The system rejects…", "Password must contain…", "Users cannot…"
- Group rules by theme, not by test category
- No implementation details (no SQL, no CSS selectors)

```
## Acceptance Criteria
### Story: [user story title]

**Format:** Rule-Oriented | **System type:** [Web / API / Mobile / Integration]

---

### Business Rules
- [Core behavioral rule 1]
- [Core behavioral rule 2]

### Validation Rules
- [Input constraint 1 — field, format, length, range]
- [Input constraint 2]

### Error Handling
- [What the system does when rule X is violated]
- [What the system does when an external dependency fails]

### Security Rules
- [Auth/permission constraint — omit if no auth or user data]

### Edge Cases
- [Boundary condition or special state rule]

---

### ✔️ Definition of Done
- [ ] [Observable outcome derived from the benefit]
- [ ] All rules in this AC set are verifiable in the target environment

---

### 📋 Notes for the QA Team
1. **Test data**: ...
2. **Environment / mocks**: ...
3. **Assumptions**: ...
4. **Open questions**: ...
```

---

### Format 3: Checklist (Condition-Based)

Best for straightforward stories where developers or QA need a quick binary pass/fail list. Every item is a condition that must be true for the story to be done.

**Writing rules:**
- Every item starts with **"Verify that…"** or **"Must…"**
- One observable condition per item — no compound statements with "and"
- Group by functional area (Core Behavior, Validations, Errors, Security)
- Items must be independently verifiable without reading others

```
## Acceptance Criteria
### Story: [user story title]

**Format:** Checklist | **System type:** [Web / API / Mobile / Integration]

---

### ✅ Core Behavior
- [ ] Verify that [main happy-path outcome 1]
- [ ] Verify that [main happy-path outcome 2]
- [ ] Must [key constraint from benefit statement]

### ⚠️ Validations
- [ ] Verify that [invalid input X] shows error "[expected message]"
- [ ] Verify that [boundary value] is accepted / rejected correctly
- [ ] Must reject [bad state] with [observable response]

### 🚫 Errors and Negative Cases
- [ ] Verify that [unauthorized access] returns [expected response]
- [ ] Verify that [external failure] shows [user-facing message] without crashing

### 🔒 Security
- [ ] Verify that [auth/permission rule] — omit section if no auth or user data

### 🔲 Edge Cases
- [ ] Verify that [edge condition] is handled without data loss or inconsistent state

---

### ✔️ Definition of Done
- [ ] All checklist items above pass in the target environment
- [ ] No regressions in [related feature, if applicable]

---

### 📋 Notes for the QA Team
1. **Test data**: ...
2. **Environment / mocks**: ...
3. **Assumptions**: ...
4. **Open questions**: ...
```

---

### Format 4: Decision Table

Best when a feature behaves differently based on combinations of inputs, roles, states, or parameters. Each row is one test case; the table makes coverage gaps visually obvious.

**Writing rules:**
- Columns: input/condition columns first, outcome column(s) last
- Every row represents one distinct, testable combination
- Don't list combinations that are logically impossible
- Use one table per independent decision domain; don't merge unrelated conditions into one giant table
- Add a plain-language summary above each table explaining what it covers

```
## Acceptance Criteria
### Story: [user story title]

**Format:** Decision Table | **System type:** [Web / API / Mobile / Integration]

---

### [Decision domain name — e.g., "Role-Based Access Control"]

[One sentence describing what this table validates]

| [Condition 1] | [Condition 2] | … | Expected Outcome |
|---|---|---|---|
| value | value | … | outcome |
| value | value | … | outcome |

---

### [Second decision domain, if applicable]

[One sentence describing what this table validates]

| [Condition 1] | [Condition 2] | Expected Outcome |
|---|---|---|
| value | value | outcome |

---

### ✔️ Definition of Done
- [ ] Every row in each table above is verified in the target environment
- [ ] No untested combinations exist for the conditions listed

---

### 📋 Notes for the QA Team
1. **Test data**: ...
2. **Environment / mocks**: ...
3. **Assumptions**: ...
4. **Open questions**: ...
```

---

### Hybrid format

When the user requests a hybrid, label each section clearly with its format and apply the writing rules for that format within its section. Example hybrid header:

```
**Format:** Gherkin (happy path + errors) + Decision Table (role permissions)
```

## Clarifications to Ask

If the story is ambiguous, ask only what is necessary before generating. Prioritize these questions:

1. **Roles and permissions**: Are there access restrictions? Can only certain roles perform the action?
2. **Validation rules**: Are there character limits, required formats, or allowed values?
3. **Integrations**: Does it depend on an external service? What should happen if it fails?
4. **Required prior state**: Does the user need to have completed a previous step?
5. **Error behavior**: What should happen when something fails? Is a message shown? Is there a rollback?

If you can infer the answers reasonably from context, do so and document assumptions in the "Notes for the QA Team" section.

---

## Example Output 1 — Web + API story

**Input:**
```
As a registered user, I want to reset my password via email,
so that I can access my account if I forget my credentials.
Rule: the reset link expires in 30 minutes.
```

**Output:**

## Acceptance Criteria
### Story: Password reset via email

**Scenarios covered:** 10 | **System type:** Web frontend + API

---

### ✅ Happy Path

```gherkin
Scenario: Request password reset with registered email
  Given the user has an active account with email "user@example.com"
  When the user requests a password reset using "user@example.com"
  Then the system sends an email with a reset link
  And the message "Check your inbox" is displayed

Scenario: Reset password with valid link
  Given the user has a reset link that is still valid (less than 30 minutes old)
  When the user enters a new valid password and confirms it
  Then the password is updated successfully
  And the user is redirected to the login page
  And all previous session tokens are invalidated
```

### ⚠️ Validations

```gherkin
Scenario: Request reset with unregistered email
  Given the email "notfound@example.com" is not registered
  When the user requests a password reset with that email
  Then the same generic message "Check your inbox" is displayed
  And no email is sent (preventing user enumeration)

Scenario Outline: New password fails security policy
  Given the user accessed a valid reset link
  When the user enters "<password>" as the new password
  Then the error "<error_message>" is displayed
  And the form is not submitted

  Examples:
    | password  | error_message                          |
    | abc       | Password must be at least 8 characters |
    | password  | Password must include a number         |
    | 12345678  | Password must include a letter         |
```

### 🚫 Negative Flows and Errors

```gherkin
Scenario: Attempt to use an expired link
  Given more than 30 minutes have passed since the link was generated
  When the user accesses the reset URL
  Then an expired link message is displayed
  And the option to request a new link is offered

Scenario: Attempt to reuse an already used link
  Given the user has already reset their password using the link
  When they attempt to access the same URL again
  Then a message indicates the link has already been used
```

### 🔒 Security

```gherkin
Scenario: Reset link token cannot be guessed
  Given a reset link was sent to "user@example.com"
  When an attacker attempts to access the reset endpoint with a random token
  Then the response indicates the token is invalid
  And no account data is exposed

Scenario: Authenticated user cannot reset another user's password via URL manipulation
  Given User A is authenticated and has a valid reset token for their own account
  When User A modifies the URL to target User B's account ID
  Then the request is rejected
  And User B's password is unchanged
```

### 🔲 Edge Cases

```gherkin
Scenario: Request multiple reset emails in a row
  Given the user requested a reset and has not yet used the link
  When the user requests another reset
  Then the previous link is invalidated
  And a new link is sent to the email

Scenario: Email entered with uppercase letters or surrounding spaces
  Given the user has an account with email "user@example.com"
  When they request a reset using "  USER@EXAMPLE.COM  "
  Then the system normalizes the email and processes the request successfully
```

### ✔️ Definition of Done

- [ ] A registered user can receive and successfully use a reset link
- [ ] Reset links expire after exactly 30 minutes
- [ ] Used links cannot be reused
- [ ] Password policy is enforced at reset (same rules as registration)
- [ ] All scenarios in this AC set pass in staging
- [ ] No regressions in the login or registration flows

### 📋 Notes for the QA Team

1. **Test data**: Active accounts with known credentials needed; at least one unregistered email.
2. **Environment / mocks**: Mock the email service to capture reset links without sending real emails. Confirm token storage location for expiry manipulation in tests.
3. **Assumptions**: Password policy (min 8 chars, must include letter and number) was inferred from common standards — confirm with PO.
4. **Open questions**: Should the reset link work across devices/browsers, or is it tied to the originating session?

---

## Example Output 2 — Pure API story

**Input:**
```
As an API consumer, I want to list users with pagination and role filtering,
so that I can build admin dashboards without loading the full dataset.
Rules: default page size is 20; maximum page size is 100; role filter accepts "admin", "editor", "viewer".
```

**Output:**

## Acceptance Criteria
### Story: List users with pagination and role filtering

**Scenarios covered:** 11 | **System type:** API/Backend

---

### ✅ Happy Path

```gherkin
Scenario: List users with default pagination
  Given more than 20 users exist in the system
  And the requester has a valid authentication token
  When GET /api/v1/users is called without pagination parameters
  Then the response returns HTTP 200
  And the body contains exactly 20 user records
  And the response includes pagination metadata (total, page, per_page, next_page_url)

Scenario: Filter users by role
  Given users with roles "admin", "editor", and "viewer" exist
  And the requester has a valid authentication token
  When GET /api/v1/users?role=admin is called
  Then the response returns HTTP 200
  And every record in the results has role "admin"
  And users with other roles are not included

Scenario: Request a specific page with custom page size
  Given 50 users exist in the system
  And the requester has a valid authentication token
  When GET /api/v1/users?page=2&per_page=10 is called
  Then the response returns HTTP 200
  And the body contains records 11–20
  And the pagination metadata reflects the correct page and total
```

### ⚠️ Validations

```gherkin
Scenario Outline: Reject invalid query parameters
  Given the requester has a valid authentication token
  When GET /api/v1/users?<param>=<value> is called
  Then the response returns HTTP 400
  And the response body identifies "<param>" as invalid

  Examples:
    | param    | value    |
    | per_page | 0        |
    | per_page | 101      |
    | per_page | abc      |
    | role     | superuser|
    | page     | -1       |

Scenario: Request page beyond total available pages
  Given exactly 15 users exist
  And the requester has a valid authentication token
  When GET /api/v1/users?page=5&per_page=10 is called
  Then the response returns HTTP 200
  And the results array is empty
  And pagination metadata correctly reflects total=15
```

### 🚫 Negative Flows and Errors

```gherkin
Scenario: Request without authentication token
  Given no Authorization header is included
  When GET /api/v1/users is called
  Then the response returns HTTP 401
  And no user data is returned

Scenario: Request with insufficient permissions
  Given the requester has a valid token with role "viewer"
  When GET /api/v1/users is called
  Then the response returns HTTP 403
  And the response body contains an appropriate permission error message
```

### 🔒 Security

```gherkin
Scenario: Response does not expose sensitive user fields
  Given the requester has a valid authentication token
  When GET /api/v1/users is called
  Then the response returns HTTP 200
  And the response body does not contain password hashes, tokens, or internal IDs

Scenario: Role filter cannot be used to escalate access
  Given the requester has a valid token with role "editor"
  When GET /api/v1/users?role=admin is called
  Then the response returns HTTP 403
  And no admin-role user data is returned
```

### 🔲 Edge Cases

```gherkin
Scenario: Combine role filter and pagination
  Given 35 users with role "editor" exist
  And the requester has a valid authentication token
  When GET /api/v1/users?role=editor&page=2&per_page=20 is called
  Then the response returns HTTP 200
  And the body contains exactly 15 records (records 21–35)
  And all records have role "editor"

Scenario: per_page capped at maximum of 100
  Given the requester has a valid authentication token
  When GET /api/v1/users?per_page=100 is called
  Then the response returns HTTP 200
  And at most 100 records are returned
```

### ✔️ Definition of Done

- [ ] Default page size of 20 is enforced when no per_page is specified
- [ ] per_page values above 100 are rejected with HTTP 400
- [ ] Role filter correctly excludes non-matching users
- [ ] Pagination metadata (total, page, next) is accurate for all valid combinations
- [ ] Sensitive fields (passwords, internal tokens) are never included in the response
- [ ] All scenarios in this AC set pass against the staging API

### 📋 Notes for the QA Team

1. **Test data**: Seed at least 50 users across all three roles ("admin", "editor", "viewer") before running filter and pagination tests.
2. **Environment / mocks**: No external service dependencies. Confirm the test database is isolated from production data.
3. **Assumptions**: The "viewer" role cannot access the user-list endpoint — inferred from the admin dashboard context. Confirm with PO.
4. **Open questions**: Should role filtering be case-insensitive (e.g., "Admin" vs "admin")? What is the sort order for returned users (creation date, name)?

---

## Example Output 3 — Rule-Oriented format

**Input:**
```
As a platform admin, I want to enforce a password policy for all user accounts,
so that accounts meet our security compliance requirements.
Rules: min 12 chars; must include uppercase, lowercase, number, and special character;
lock account after 5 consecutive failed logins; cannot reuse last 5 passwords.
Format: Rule-Oriented
```

**Output:**

## Acceptance Criteria
### Story: Password policy enforcement

**Format:** Rule-Oriented | **System type:** API/Backend + Web frontend

---

### Business Rules

- New passwords must be set through the password-change or reset flow — they cannot be patched directly via the user API
- Password policy applies to both new account registration and password reset
- An admin cannot bypass policy enforcement on behalf of another user

### Validation Rules

- Password must be at least 12 characters long
- Password must contain at least one uppercase letter (A–Z)
- Password must contain at least one lowercase letter (a–z)
- Password must contain at least one digit (0–9)
- Password must contain at least one special character (!@#$%^&*…)
- Password must not match any of the user's last 5 passwords
- All five validation rules are checked before returning an error — the response lists every violation, not just the first

### Error Handling

- When a new password violates one or more rules, the system returns a descriptive error listing each violation
- When the account is locked, all authenticated requests from that account return HTTP 403 with a "account locked" message
- Admins receive an audit log entry when an account is locked

### Security Rules

- Failed login attempt counter increments on every failed authentication attempt, regardless of which credential was wrong
- The account is locked after exactly 5 consecutive failed attempts — not 4, not 6
- The lock is not automatically lifted after a timeout; it requires an admin action or a verified unlock flow
- The last-5-passwords check uses a secure hash comparison — plaintext passwords are never stored for comparison

### Edge Cases

- A password that meets all five rules but matches a recent password is rejected with a specific "cannot reuse recent password" message
- Resetting a locked account's password also resets the failed-attempt counter to 0
- If the user changes their password successfully mid-lockout-sequence (e.g., resets via email), the counter resets

---

### ✔️ Definition of Done

- [ ] A password not meeting any single rule is rejected with a clear, specific error
- [ ] Account locks after exactly 5 consecutive failed logins
- [ ] Last 5 passwords cannot be reused
- [ ] Locked accounts cannot authenticate until unlocked
- [ ] All rules verified in staging against both the API and the UI form

---

### 📋 Notes for the QA Team

1. **Test data**: Create test accounts with known password history (at least 5 prior passwords seeded).
2. **Environment / mocks**: No external dependencies. Confirm the password history table is populated in the test DB.
3. **Assumptions**: "Consecutive" means no successful login in between — a successful login resets the counter. Confirm with PO.
4. **Open questions**: Is there a manual admin unlock flow, or only via the password-reset email? What is the lockout audit log destination?

---

## Example Output 4 — Checklist format

**Input:**
```
As a content editor, I want to save an article as a draft,
so that I can continue editing it later without publishing it.
Format: Checklist
```

**Output:**

## Acceptance Criteria
### Story: Save article as draft

**Format:** Checklist | **System type:** Web frontend + API

---

### ✅ Core Behavior

- [ ] Verify that a "Save Draft" button is visible when creating or editing an article
- [ ] Verify that clicking "Save Draft" saves the current content without publishing the article
- [ ] Verify that a success toast notification appears after saving
- [ ] Verify that the article is accessible in the editor's drafts list after saving
- [ ] Verify that reopening a draft loads the exact content that was last saved

### ⚠️ Validations

- [ ] Verify that saving a draft with no title shows an inline error on the title field
- [ ] Verify that a draft with no body content can be saved (body is not required for drafts)
- [ ] Verify that saving while a previous save is in progress does not trigger duplicate requests

### 🚫 Errors and Negative Cases

- [ ] Verify that a network error during save shows a retry prompt and does not discard the content
- [ ] Verify that an unauthenticated user cannot save a draft via a direct API call
- [ ] Verify that a user without "editor" role cannot access the draft-save endpoint

### 🔒 Security

- [ ] Verify that an editor cannot save a draft under another user's account via URL or payload manipulation
- [ ] Verify that draft content is not visible in the published articles list

### 🔲 Edge Cases

- [ ] Verify that saving a draft immediately after a previous save does not create duplicate draft records
- [ ] Verify that a draft saved with maximum-length content (title and body at their character limits) is stored and retrieved correctly

---

### ✔️ Definition of Done

- [ ] All checklist items above pass in the target environment
- [ ] Draft articles do not appear in the public-facing article list
- [ ] No regressions in the article publish flow

---

### 📋 Notes for the QA Team

1. **Test data**: Accounts with "editor" role needed; at least one existing draft to verify re-open behavior.
2. **Environment / mocks**: No external dependencies. Confirm the article-save endpoint is not rate-limited in staging.
3. **Assumptions**: Draft saving does not require the article body to be non-empty — confirm with PO.
4. **Open questions**: Is there an auto-save interval in addition to the manual "Save Draft" button? What is the maximum allowed title length?

---

## Example Output 5 — Decision Table format

**Input:**
```
As a store manager, I want the checkout system to apply discounts and shipping fees
based on customer membership tier,
so that loyal customers receive the correct pricing automatically.
Tiers: Guest, Member, VIP. Member gets 10% discount and $5 shipping. VIP gets 20% discount and free shipping. Guest gets no discount and $10 shipping.
Format: Decision Table
```

**Output:**

## Acceptance Criteria
### Story: Membership-tier-based discount and shipping

**Format:** Decision Table | **System type:** Web frontend + API

---

### Discount and Shipping Calculation by Membership Tier

These rules apply at checkout. Every tier must produce exactly the values in the table below.

| Customer Tier | Discount Applied | Shipping Fee | Net Price Formula |
|---|---|---|---|
| Guest | 0% | $10.00 | subtotal + $10.00 |
| Member | 10% | $5.00 | subtotal × 0.90 + $5.00 |
| VIP | 20% | $0.00 (Free) | subtotal × 0.80 |

---

### Discount Eligibility by Cart Conditions

Discounts apply to the item subtotal only — not to taxes or third-party fees.

| Condition | Discount Applied? | Notes |
|---|---|---|
| Cart contains only sale items | Yes | Member/VIP discount stacks on sale price |
| Cart contains a gift card | No | Gift cards are excluded from discount calculation |
| Cart is empty | N/A | Checkout button is disabled |
| Coupon code also applied | Yes (cumulative) | Member/VIP discount applied first, then coupon |

---

### Tier Determination Rules

| Scenario | Assigned Tier |
|---|---|
| User is not logged in | Guest |
| User is logged in, no membership | Guest |
| User has active "Member" subscription | Member |
| User has active "VIP" subscription | VIP |
| User's membership is expired | Guest (downgraded until renewed) |

---

### ✔️ Definition of Done

- [ ] Every row in the "Discount and Shipping" table is verified at checkout in staging
- [ ] Expired memberships are treated as Guest tier automatically
- [ ] Gift cards are never discounted
- [ ] Discount is calculated on item subtotal only, not on taxes

---

### 📋 Notes for the QA Team

1. **Test data**: One account per tier needed (Guest = unauthenticated, Member and VIP accounts with active subscriptions, one expired-membership account).
2. **Environment / mocks**: Confirm the membership-tier lookup is seeded correctly in the staging database.
3. **Assumptions**: Coupon discount is applied after the membership discount (not before). Confirm the order of operations with PO.
4. **Open questions**: Is there a "Pro" or other tier not listed here? What happens if a VIP applies a coupon that would bring the price below zero?
