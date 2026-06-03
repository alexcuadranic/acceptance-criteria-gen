# Acceptance Criteria Generator Skill

This skill generates acceptance criteria from user stories in four output formats, with support for Web frontend, API/backend, Mobile, and External integrations.

## Files in this skill

- [SKILL.md](.claude/skills/acceptance-criteria-gen/SKILL.md) — skill definition and usage guidance.
- [references/web-patterns.md](.claude/skills/acceptance-criteria-gen/references/web-patterns.md) — common web frontend scenario templates.
- [references/api-patterns.md](.claude/skills/acceptance-criteria-gen/references/api-patterns.md) — common API/backend scenario templates.
- [references/mobile-patterns.md](.claude/skills/acceptance-criteria-gen/references/mobile-patterns.md) — common mobile scenario templates.
- [references/integration-patterns.md](.claude/skills/acceptance-criteria-gen/references/integration-patterns.md) — common external integration scenario templates.

## How to use

1. Open the skill in your chat interface.
2. Use the slash command or ask for acceptance criteria for a user story.
3. Provide a user story in the format:
   ```text
   As a [role], I want [action], so that [benefit].
   [Optional additional context: business rules, constraints, notes]
   ```
4. Optionally specify a format (see below). If omitted, the skill asks before generating.
5. If the story is ambiguous, the skill will ask for the needed clarifications.

## Output formats

### 1. Gherkin (default)
Given/When/Then BDD scenarios. Best for teams using Cucumber, Behave, SpecFlow, or any BDD tool.

```text
Scenario: Reset password with valid link
  Given the user has a reset link that is still valid
  When the user enters a new valid password and confirms it
  Then the password is updated successfully
  And the user is redirected to the login page
```

### 2. Rule-Oriented
Bulleted business rules and constraints. Best for technical specs, compliance requirements, or backend-heavy stories where the "what the system must enforce" matters more than the user journey.

```text
### Validation Rules
- Password must be at least 12 characters long
- Password must contain at least one uppercase letter and one special character
- User is locked out after 5 consecutive failed login attempts
```

### 3. Checklist
"Verify that…" / "Must…" condition statements. Best for straightforward stories, sprint review demos, or when developers and QA need a quick binary pass/fail list.

```text
### ✅ Core Behavior
- [ ] Verify that the "Save Draft" button is visible when editing an article
- [ ] Verify that clicking "Save Draft" retains the article without publishing it
- [ ] Verify that a success toast notification appears upon saving
```

### 4. Decision Table
A grid mapping inputs, roles, or conditions to expected outcomes. Best for role-based behavior, pricing tiers, state machines, or any story with many input combinations.

```text
| Customer Tier | Discount Applied | Shipping Fee |
|---|---|---|
| Guest         | 0%               | $10.00       |
| Member        | 10%              | $5.00        |
| VIP           | 20%              | Free         |
```

### Hybrid
You can combine formats within a single output, e.g., "Gherkin for the happy path, Decision Table for the role-permissions section."

## Example prompts

### Gherkin (default — no format needed)
```text
As an administrator, I want to deactivate a user account,
so that inactive accounts cannot access the system.
The deactivation should be reversible by support staff.
```

### Rule-Oriented
```text
As a platform admin, I want to enforce a password policy for all user accounts,
so that accounts meet our security compliance requirements.
Format: Rule-Oriented
```

### Checklist
```text
As a content editor, I want to save an article as a draft,
so that I can continue editing it later without publishing it.
Format: Checklist
```

### Decision Table
```text
As a store manager, I want the checkout system to apply discounts
based on customer membership tier.
Tiers: Guest (0%, $10 shipping), Member (10%, $5 shipping), VIP (20%, free shipping).
Format: Decision Table
```

### Hybrid
```text
As a billing admin, I want to cancel a subscription,
so that the customer stops being charged immediately.
Format: Gherkin for happy path and errors, Decision Table for refund eligibility by plan type.
```

## Expected output structure

Every format generates these sections:

```
## Acceptance Criteria
### Story: [user story title]

**Format:** [selected format] | **System type:** [Web / API / Mobile / Integration]

---

[Format-specific scenario content]

---

### ✔️ Definition of Done
- [ ] ...

---

### 📋 Notes for the QA Team
1. Test data: ...
2. Environment / mocks: ...
3. Assumptions: ...
4. Open questions: ...
```

## Reference patterns

Use the files in the `references/` folder for system-specific pattern examples and phrasing guidance. Each reference file also includes `Scenario Outline` (parameterized) patterns for data-driven test cases.
