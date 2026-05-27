# Scenario Patterns — Mobile (iOS / Android)

This file provides Gherkin patterns for common mobile-specific scenarios: connectivity, app lifecycle, permissions, layout/orientation, notifications, performance, and storage.

---

## Connectivity and network

```gherkin
Scenario: Action attempted with no connectivity
  Given the device has no internet connection
  When the user attempts [network-dependent action]
  Then a clear message indicating lack of connectivity is shown to the user
  And the operation does not leave the app in an inconsistent state

Scenario: Connection lost during an in-progress operation
  Given the user started [action] while connected
  When the network drops before the operation completes
  Then an appropriate error is shown
  And entered data is preserved for retry

Scenario: Automatic sync after reconnection
  Given the user lost connectivity and later regains signal
  When the app detects reconnection
  Then pending data is synchronized automatically
  And the user is notified that sync succeeded

Scenario: Operation under slow network conditions
  Given the device has high latency (>2000ms)
  When the user performs a data upload or network request
  Then a visible progress indicator is shown
  And the app remains responsive (no freezes or blank screens)
```

---

## App lifecycle

```gherkin
Scenario: App moved to background during a critical operation
  Given the user started a critical operation (e.g. payment, form submission)
  When the user presses Home and the app moves to the background
  Then the operation either completes or progress is saved and restored on return
  And the user is informed of the final result when they return to the app

Scenario: App killed by OS and relaunched
  Given the user had a partially completed form
  When the OS terminates the app and the user relaunches it
  Then the form state is restored from the last auto-save point

Scenario: Interruption by incoming call
  Given the user is in the middle of a multi-step flow
  When an incoming call interrupts the app
  Then when the user returns they resume where they left off
  And no data from the active flow is lost

Scenario: App updated while user session is active
  Given an update is installed while the user is signed in
  When the user continues using the app after update
  Then the session remains valid or a clear re-authentication prompt is shown
```

---

## Device permissions

```gherkin
Scenario: Camera permission denied by user
  Given the user denied camera permission at the OS level
  When the user attempts a camera-required feature
  Then a message explains why the permission is needed
  And the app offers a direct link to the OS settings

Scenario: First-time permission prompt
  Given the app needs access to [camera/location/notifications] for the first time
  When the user accesses the feature
  Then the native OS permission dialog is shown
  And if the user denies permission the feature is disabled with an explanatory message

Scenario: Permission revoked from OS settings
  Given the user previously granted a permission and later revoked it in settings
  When the user tries to use the related feature
  Then the app detects the missing permission and informs the user without crashing
```

---

## Orientation and screen layout

```gherkin
Scenario: Screen rotation during a flow
  Given the user is filling a form in portrait mode
  When the device rotates to landscape
  Then the layout adapts correctly to the new orientation
  And any entered data is preserved

Scenario: UI on small screens (4" devices)
  Given the user has a 4-inch device
  When they navigate to [screen/context]
  Then all UI elements are visible and usable without overlap
  And text is not truncated or unreadable
```

---

## Push notifications

```gherkin
Scenario: Tap notification when app is closed
  Given the user received a push notification of type [X]
  And the app was not running
  When the user taps the notification
  Then the app opens to the screen relevant to the notification content

Scenario: Notification received while app is in foreground
  Given the user has the app open and active
  When a push notification arrives
  Then an in-app banner is displayed
  And it does not interrupt the user’s current action
```

---

## Performance and storage

```gherkin
Scenario: Device with low available storage
  Given the device has less than 100 MB available
  When the app attempts to save data or download content
  Then the app shows a warning about insufficient space
  And existing data is not corrupted

Scenario: Load list with many items
  Given more than 500 records exist
  When the user opens the list screen
  Then the list renders within 2 seconds
  And scrolling remains smooth without visible jank
```

---

## Parameterized scenarios (Scenario Outline)

Use `Scenario Outline` for mobile scenarios that vary by device, OS version, or network condition:

```gherkin
Scenario Outline: Form validation across input types
  Given the user has the [context] form open on a mobile device
  When they enter "<value>" in the "<field>" field and tap Submit
  Then the inline error "<error_message>" is displayed
  And the keyboard remains open on the field with the error

  Examples:
    | field  | value      | error_message                  |
    | phone  | 123        | Phone number must be 10 digits |
    | phone  | abc        | Phone must contain only digits |
    | zip    | 1234       | ZIP must be 5 digits           |

Scenario Outline: Handle different network degradation levels
  Given the device is on a "<network_condition>" connection
  When the user submits a form with a file attachment
  Then "<expected_behavior>"

  Examples:
    | network_condition | expected_behavior                                    |
    | offline           | Offline error is shown and form data is preserved    |
    | 2G (high latency) | Progress indicator shown; form remains responsive    |
    | WiFi              | Upload completes normally with success confirmation  |
```

---

## Notes
- Prefer observable assertions in `Then` steps (UI messages, persisted state, HTTP codes where applicable).
- Include test harnesses or device lab requirements for reproducible QA (network throttling, backgrounding, low-storage emulation).
- When applicable, reference platform specifics (iOS background fetch behavior, Android Doze modes) in the story context.
- Use `Scenario Outline` when ≥3 scenarios share the same structure with only data changing.
