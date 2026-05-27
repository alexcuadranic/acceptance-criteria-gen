# Acceptance Criteria Generator Skill

This skill generates acceptance criteria in Gherkin format from user stories, with support for Web frontend, API/backend, Mobile, and External integrations.

## Files in this skill

- `SKILL.md` — skill definition and usage guidance.
- `references/web-patterns.md` — common web frontend scenario templates.
- `references/api-patterns.md` — common API/backend scenario templates.
- `references/mobile-patterns.md` — common mobile scenario templates.
- `references/integration-patterns.md` — common external integration scenario templates.

## How to use

1. Open the skill in your chat interface.
2. Use the slash command or ask for acceptance criteria for a user story.
3. Provide a user story in the format:
   ```text
   As a [role], I want [action], so that [benefit].
   [Optional additional context: business rules, constraints, notes]
   ```
4. If the story is ambiguous, the skill will ask for the needed clarifications.

## Example prompts

### Example 1

```text
As an administrator, I want to deactivate a user account,
so that inactive accounts cannot access the system.
The deactivation should be reversible by support staff.
```

### Example 2

```text
As a mobile app user, I want to upload a photo while offline,
so that my content is queued and posted when connectivity returns.
```

## Expected output structure

The generated output should follow this structure:

```
## Acceptance Criteria
### Story: [user story title]

**Scenarios covered:** [number] | **System type:** [Web / API / Mobile / Integration]

---

### ✅ Happy Path

[gherkin scenarios]

---

### ⚠️ Validations

[gherkin scenarios]

---

### 🚫 Negative Flows and Errors

[gherkin scenarios]

---

### 🔲 Edge Cases

[gherkin scenarios]

---

### 📋 Notes for the QA Team

[observations or assumptions]
```

## Reference patterns

Use the files in the `references/` folder for system-specific pattern examples and phrasing guidance.
