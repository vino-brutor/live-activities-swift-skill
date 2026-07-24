# Interactive buttons with App Intents

A Live Activity can include a tappable `Button` or `Toggle` that runs code without opening the app — canceling a delivery, pausing a timer, marking a step done. This only works if the action is expressed as an **App Intent** conforming to `LiveActivityIntent`, not a plain SwiftUI closure — Live Activities don't run arbitrary app code directly, since the extension process is sandboxed and short-lived.

## 1. Define the intent

Put this in a file/target visible to **both** the app and the Widget Extension (a shared framework, or just added to both target memberships — same rule as `ActivityAttributes`):

```swift
import AppIntents

struct CancelDeliveryIntent: LiveActivityIntent {
    static var title: LocalizedStringResource = "Cancel Delivery"

    @Parameter(title: "Order ID")
    var orderID: String

    init() {}
    init(orderID: String) { self.orderID = orderID }

    func perform() async throws -> some IntentResult {
        try await DeliveryService.shared.cancel(orderID: orderID)
        return .result()
    }
}
```

`LiveActivityIntent` (as opposed to a plain `AppIntent`) tells the system this intent should run inside your **app's** process when tapped from the Live Activity, rather than being restricted to the widget extension's sandbox — so `perform()` has normal access to your app's services, database, networking stack, etc.

## 2. Wire it into the layout

```swift
DynamicIslandExpandedRegion(.bottom) {
    HStack {
        ProgressView(value: context.state.progress)
            .tint(.orange)
        Button(intent: CancelDeliveryIntent(orderID: context.attributes.orderNumber)) {
            Image(systemName: "xmark.circle.fill")
        }
        .tint(.red)
    }
}
```

The same `Button(intent:)` / `Toggle(intent:)` pattern works in the Lock Screen view, not just the expanded Dynamic Island.

## Where buttons are (and aren't) allowed

- **Lock Screen card and expanded Dynamic Island**: buttons and toggles are supported.
- **Compact leading/trailing and minimal**: not meant for interactive controls — those regions are read-only glances. Trying to cram a button in there fights the space budget and the system's expectations for that state; keep actions in the expanded/Lock Screen presentations.
- Keep `perform()` fast — under roughly a second. The app briefly wakes in the background to run it, and a slow intent makes the tap feel unresponsive since there's no loading UI inside the Live Activity to fall back on.

## Common mistakes

- Conforming to `AppIntent` instead of `LiveActivityIntent` — it'll compile, but tapping the button silently does nothing (or the system rejects it) because the intent isn't authorized to run from a Live Activity context.
- Forgetting to add the intent type to both the app and widget extension targets — same target-membership issue as `ActivityAttributes`.
- Doing heavy work (network calls with no timeout, large database writes) directly in `perform()` without a time budget — wrap slow operations so they can bail out gracefully rather than leaving the tap hanging.
- Expecting the button to update the Live Activity's UI immediately as a side effect of `perform()` — it doesn't automatically; if the tap should change what's displayed, `perform()` needs to explicitly call `activity.update(...)` (or trigger a push update) itself, the same way any other state change would.
