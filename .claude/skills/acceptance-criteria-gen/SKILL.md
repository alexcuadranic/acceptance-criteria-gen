---
name: acceptance-criteria-gen
description: >
  Generate acceptance criteria in Gherkin format (Given/When/Then) from user stories.
  Use this whenever the user provides a story in the format "As a [role], I want [action], so that [benefit]"
  and needs acceptance criteria, test scenarios, or done criteria. Also apply when the user mentions phrases
  like "define ACs", "acceptance criteria", "Gherkin scenarios", "test cases for this story",
  "what should this user story test", or "test coverage for this ticket". Works for any type of application:
  Web, APIs/Backend, Mobile, and systems with external integrations.
argument-hint: 'Provide a user story in As a [role], I want [action], so that [benefit] format.'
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

### 1. Analyze the story

Extract these elements:
- **Role**: Who performs the action? Does the role have special permissions?
- **Action**: What does the user do? Which system responds?
- **Benefit**: What value is achieved? This helps define when the feature is "good enough"
- **System type involved**: Web frontend, API/Backend, Mobile, External integration
- **Implicit business rules**: Validations, constraints, alternate flows implied by the story

### 2. Identify scenario categories

Always consider these categories for each story:

| Category | Description | Priority |
|---|---|---|
| Happy path | Main successful flow with valid data | High |
| Input validations | Empty fields, wrong formats, invalid lengths | High |
| Permissions and roles | Unauthorized access, expired sessions | High |
| Edge cases | Boundary values, extreme inputs, special conditions | Medium |
| Concurrency / state | Double submit, inconsistent status | Medium |
| External integration | Timeout, service down, unexpected response | As applicable |
| Mobile-specific | Orientation, slow network, app backgrounded | As applicable |

### 3. Generate Gherkin scenarios

Follow these writing rules:

**Scenario structure:**
```gherkin
Scenario: [Descriptive name in active voice]
  Given [initial system state or precondition]
  And [additional precondition if needed]
  When [user action or event]
  Then [observable expected outcome]
  And [additional outcome if needed]
```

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

## Output Format

Deliver the criteria organized as follows:

```
## Acceptance Criteria
### Story: [user story title]

**Scenarios covered:** [number] | **System type:** [Web / API / Mobile / Integration]

---

### ✅ Happy Path

[gherkin scenarios for the main flow]

---

### ⚠️ Validations

[scenarios for input validation and business rules]

---

### 🚫 Negative Flows and Errors

[scenarios for errors, denied access, external failures]

---

### 🔲 Edge Cases

[scenarios for boundary values, concurrency, special states]

---

### 📋 Notes for the QA Team

[special considerations, test data dependencies, required environments, mocks]
```

## Clarifications to Ask

If the story is ambiguous, ask only what is necessary before generating. Prioritize these questions:

1. **Roles and permissions**: Are there access restrictions? Can only certain roles perform the action?
2. **Validation rules**: Are there character limits, required formats, or allowed values?
3. **Integrations**: Does it depend on an external service? What should happen if it fails?
4. **Required prior state**: Does the user need to have completed a previous step?
5. **Error behavior**: What should happen when something fails? Is a message shown? Is there a rollback?

If you can infer the answers reasonably from context, do so and document assumptions in the "Notes for the QA Team" section.

## Reference Patterns by System Type

Read the relevant file for detailed patterns if needed:

- **Web frontend** → [references/web-patterns.md](./references/web-patterns.md)
- **APIs / Backend** → [references/api-patterns.md](./references/api-patterns.md)
- **Mobile** → [references/mobile-patterns.md](./references/mobile-patterns.md)
- **External integrations** → [references/integration-patterns.md](./references/integration-patterns.md)

For more examples, open the `references/` folder in this skill.

---

## Example Output

**Input:**
```
As a registered user, I want to reset my password via email,
so that I can access my account if I forget my credentials.
Rule: the reset link expires in 30 minutes.
```

**Output:**

## Acceptance Criteria
### Story: Password reset via email

**Scenarios covered:** 8 | **System type:** Web frontend + API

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

Scenario: New password fails security policy
  Given the user accessed the reset link and it is valid
  When the user enters a password shorter than 8 characters
  Then a message describing the password requirements is displayed
  And the form is not submitted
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

### 🔲 Edge Cases

```gherkin
Scenario: Request multiple reset emails in a row
  Given the user requested a reset and has not yet used the link
  When the user requests another reset
  Then the previous link is invalidated
  And a new link is sent to the email

Scenario: Email entered with uppercase letters or spaces
  Given the user has an account with email "user@example.com"
  When they request a reset using "  USER@EXAMPLE.COM  "
  Then the system normalizes the email and processes the request successfully
```

### 📋 Notes for the QA Team

- Mock the email service to verify delivery without sending real emails
- Validate that the reset token is unique and cryptographically secure
- Confirm active sessions are invalidated after password reset
- The generic message for unregistered emails is intentional for anti-enumeration
