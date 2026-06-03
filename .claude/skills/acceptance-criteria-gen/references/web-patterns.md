# Scenario Patterns — Web Frontend

This file contains Gherkin patterns for common web frontend scenarios: forms and input validation, navigation and UI state, accessibility, loading and feedback, responsive behavior, and frontend safety.

---

## Common categories and examples

### Forms and input validation

```gherkin
Scenario: Submit form with required field left blank
  Given the user has the [context] form open
  When they attempt to submit without filling the "[field name]" field
  Then an inline error message is shown next to the empty field
  And the form is not submitted to the server

Scenario: Field with invalid format
  Given the user is filling in the "[field name]" field
  When they enter a value with invalid format (e.g. "[invalid value]")
  Then the expected validation message "[expected message]" is shown
  And the focus remains on the field with the error

Scenario: Exceed maximum allowed length
  Given the "[field name]" field has a limit of [N] characters
  When the user attempts to enter more than [N] characters
  Then input is restricted to the maximum allowed length
  And a remaining-characters counter is displayed
```

### Navigation and UI state

```gherkin
Scenario: Navigate away with unsaved changes
  Given the user has unsaved changes in the form
  When they attempt to navigate away from the page
  Then a confirmation dialog is displayed
  And changes are preserved if the user cancels navigation

Scenario: Reload page with form state
  Given the user has partially completed the form
  When they reload the browser page
  Then the state is either preserved or cleared according to the system policy

Scenario: Multiple tabs open in the same session
  Given the user is signed in on two browser tabs
  When the user logs out in one tab
  Then the other tab redirects to the login page on the next authenticated action
```

### Accessibility and usability

```gherkin
Scenario: Fully navigable by keyboard
  Given the user relies on keyboard-only navigation
  When they tab through all interactive elements in the form
  Then all fields, buttons, and controls are reachable and visibly focused

Scenario: Error message announced to screen readers
  Given the user uses a screen reader
  When a validation error appears on the form
  Then the error message is announced automatically by the screen reader
```

### Visual feedback and loading states

```gherkin
Scenario: Show loading state for slow operations
  Given the user submits a form that requires processing
  When the response takes longer than 1 second
  Then a visible loading indicator is displayed
  And the submit button is disabled to prevent double submit

Scenario: Success notification after completed action
  Given the user completed an action successfully
  When the system confirms the result
  Then a success notification is shown
  And the notification auto-dismisses after [N] seconds

Scenario: Handle client-side network error
  Given the user briefly loses connectivity
  When they attempt a network-dependent action
  Then a friendly network error message is shown
  And an option to retry is provided
```

### Responsive and cross-browser compatibility

```gherkin
Scenario: Viewport mobile layout
  Given the user accesses the site from a device with 375px width
  When they navigate to the [context] page
  Then elements are visible without horizontal scrolling
  And interactive elements meet a minimum touch size of 44x44px

Scenario: Cross-browser compatibility
  Given the user accesses the app from [Chrome / Firefox / Safari / Edge]
  When they perform the primary flow for [story]
  Then the behavior matches the expected outcome across supported browsers
```

### Frontend security

```gherkin
Scenario: Prevent double submit
  Given the user clicked the "Submit" button
  When the request is in progress
  Then the button is disabled until the server response returns
  And duplicate requests are not generated

Scenario: Inputs protected against XSS
  Given a free-text input accepts user-provided content
  When a user enters malicious script (e.g. "<script>alert('xss')</script>")
  Then the content is rendered as plain text and not executed
```

### Parameterized scenarios (Scenario Outline)

Use `Scenario Outline` when the same flow repeats with different data values — typically for multi-format validation, boundary checks, or role-based behavior:

```gherkin
Scenario Outline: Reject invalid input formats in "<field>" field
  Given the user has the [context] form open
  When they enter "<value>" in the "<field>" field and attempt to submit
  Then the validation error "<error_message>" is displayed
  And the form is not submitted

  Examples:
    | field   | value              | error_message                     |
    | email   | notanemail         | Must be a valid email address     |
    | email   | missing@           | Must be a valid email address     |
    | phone   | 12345              | Phone must be 10 digits           |
    | phone   | not-a-number       | Phone must contain only digits    |

Scenario Outline: Field length boundary validation
  Given the "<field>" field has a maximum of <max_chars> characters
  When the user enters a value of exactly <input_length> characters
  Then the form <outcome>

  Examples:
    | field       | max_chars | input_length | outcome               |
    | username    | 20        | 20           | is submitted normally |
    | username    | 20        | 21           | shows a length error  |
    | description | 500       | 500          | is submitted normally |
    | description | 500       | 501          | shows a length error  |
```

---

## Notes
- Favor observable assertions in `Then` steps (UI messages, DOM state, persisted data).
- Include accessibility checks (keyboard navigation, ARIA attributes, screen reader announcements) in acceptance criteria.
- Specify maximum acceptable times for loading states and animations where performance is critical.
- Use `Scenario Outline` when ≥3 scenarios share the same structure with only data changing.
