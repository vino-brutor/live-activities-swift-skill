# Common errors and how to diagnose them

Use this list both preventively (mentally check while writing code) and reactively (when the user shows up with "it's not working").

## "Activity.request throws / activity never appears"
- Most common cause: missing `NSSupportsLiveActivities = true` in the Info.plist of the **app**, not the extension.
- Second most common: the user turned off Live Activities for this app in Settings → [App] → Live Activities, or disabled them globally in Settings → Face ID & Passcode → Live Activities. That's a device-owner choice, not a code bug — always guard with `ActivityAuthorizationInfo().areActivitiesEnabled` and show an empty state rather than assuming the request will succeed.
- Third: hit the practical limit of simultaneous active Live Activities for the app — end stale ones (`activity.end(...)`) before starting new ones, or inspect `Activity<T>.activities` to see what's already running.

## "Dynamic Island doesn't expand / shows nothing"
- Only shows up on devices with a physical Dynamic Island (iPhone 14 Pro and later). On other devices, the Live Activity still shows on the Lock Screen — that's expected, not a bug. Always design the Lock Screen view to stand on its own.
- Confirm all four regions are implemented (`compactLeading`, `compactTrailing`, `minimal`, and the `expanded` regions) — a missing region can make the system render nothing instead of falling back gracefully.

## "Update doesn't reflect in the UI"
- The view must read from `context.state` (the current `ContentState`) for anything dynamic — if a view accidentally reads a value from `context.attributes` (fixed at creation) expecting it to change, it never will.
- Local updates: confirm `activity.update(...)` is being called on the actual stored `Activity` reference returned by `Activity.request` — don't re-create a fresh reference and call update on that.
- Remote updates: see `push-updates.md` — field names in the JSON `content-state` must match the Swift `ContentState` exactly, including case.
- The activity's `staleDate` may have passed, which dims the UI but doesn't necessarily mean the data didn't update — check whether the visual issue is dimming vs. actually stale data.

## "Widget Extension fails to compile"
- `ActivityAttributes` and `ContentState` need **target membership in both** the app and the extension — if the struct only exists in one target, the other can't see the type.
- `import ActivityKit` is needed in both the app and the extension.
- Certain SwiftUI components can't be used inside a Live Activity view (see the restriction list in `activitykit-ui.md`) — "cannot use X in a widget" errors usually trace back to one of those.
- Under Swift 6 strict concurrency (the default for new widget extension targets), `ContentState` also needs `Sendable` conformance, not just `Codable, Hashable`.

## "Interactive button does nothing when tapped"
- The intent must conform to `LiveActivityIntent`, not just `AppIntent` — see `interactive-buttons.md`.
- The intent type needs to be visible to both the app and the widget extension targets, same as `ActivityAttributes`.
- If `perform()` is slow or hangs (an un-timed-out network call, for example), the tap can feel completely unresponsive since there's no in-activity loading state.

## "Works in the Simulator but not on device" (or the reverse)
- Remote push: the Simulator can't receive genuine push notifications from Apple's servers. Use `xcrun simctl push <device> <bundle-id> payload.json` to simulate locally, but real end-to-end testing needs a physical device plus a working server/certificate setup.
- Dynamic Island: only renders on physical devices with the notch cutout, or Simulator models that have one (e.g. iPhone 15/16 Pro). Compact states in particular are worth double-checking on a real device — they're the hardest to judge accurately in the Simulator.

## "Push accepted by APNs but nothing changes"
- A `200` response from APNs only confirms delivery to Apple's servers, not that the payload was valid for your `ContentState`. Check for a mismatched field name/type first.
- Payload over the 4 KB limit is typically rejected with `413 PayloadTooLarge` — trim `ContentState` rather than assuming size isn't the issue.
- `attributes-type` (for `start` events) has to match the Swift type name exactly, or the system can't decode the payload into the right `ActivityAttributes`.

## "Activity keeps showing after it logically ended"
- Call `activity.end(...)` explicitly — a Live Activity doesn't disappear on its own just because the underlying event "finished" in app logic; the system has no way to know that until you tell it.
- `dismissalPolicy` controls how long it stays visible after `end()`: `.immediate` removes it right away, `.after(date)` keeps it up until a specific time (useful for briefly showing "Delivered!" before it goes away), `.default` lets the system decide (up to ~4 hours).
- Remember the hard lifetime ceiling: roughly 8 hours active + 4 hours stale (~12 hours total) — iOS ends the activity past that point regardless of app or server logic.
