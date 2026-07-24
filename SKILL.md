---
name: live-activities-swift
description: Guides building iOS Live Activities in Swift with ActivityKit — Lock Screen UI, Dynamic Island (compact/minimal/expanded states), starting/updating/ending activities locally, push-to-start and remote push updates via APNs, and interactive App Intents buttons. Use this skill whenever the user mentions Live Activities, ActivityKit, Dynamic Island, real-time Lock Screen widgets, push-to-start, push-to-update, or wants to add live tracking UI (delivery status, sports score, timer, workout, ride) that appears on the Lock Screen and Dynamic Island. Also use it when the user is setting up a Widget Extension target specifically for a Live Activity, or asks about ActivityAttributes/ContentState design, push tokens, relevanceScore, dismissal policies, or Info.plist keys like NSSupportsLiveActivities.
---

# Live Activities in Swift (ActivityKit)

Live Activities are widgets that stay alive on the Lock Screen and in the Dynamic Island (iPhone 14 Pro and later) while an event is in progress — a delivery, a race, a timer, a sports score. They're built with the **ActivityKit** framework + SwiftUI, and they live inside a **Widget Extension target**, not the main app.

Before writing any code, understand with the user **what event the activity represents** and **which data changes over time vs. which is fixed**. That distinction is the foundation of everything — it becomes `ActivityAttributes` (fixed) and `ContentState` (dynamic).

## Flow overview

1. Add a Widget Extension target and enable Live Activities (Info.plist)
2. Model `ActivityAttributes` (fixed data + dynamic `ContentState`)
3. Build the Lock Screen UI (`ActivityConfiguration`)
4. Build the Dynamic Island states (expanded, compact, minimal)
5. Start, update, and end the Activity locally from the app
6. (Optional) Push-to-start and remote push updates via APNs
7. (Optional) Interactive buttons backed by App Intents

Treat steps 1–5 as the default path for any Live Activity request. Only go into step 6 (`references/push-updates.md`) if the user mentions server-driven updates, a backend, push tokens, or starting an activity without the app in the foreground — it's considerably more involved and shouldn't be offered by default. Same for step 7 (`references/interactive-buttons.md`) — only when the user wants the activity itself to be tappable/actionable, not just informational.

Worth knowing up front: a Live Activity isn't just an iPhone thing. With no extra code, the same activity also surfaces on the Home Screen, in the Mac menu bar, on CarPlay's Home Screen, and (watchOS 11+/iOS 18+) in the Apple Watch Smart Stack — but it's explicitly **not supported on visionOS**. If the user is designing the visuals carefully, or their app also targets Watch or Vision Pro, pull in `references/platform-presence-and-design.md`.

Check `references/gotchas.md` before finishing any Live Activity task — it collects the most common mistakes (forgetting the Info.plist flag, an oversized `ContentState`, missing target membership, etc.) and is worth a quick mental pass while writing code, not just when something breaks.

---

## Step 1: Widget Extension target + Info.plist

Live Activities live inside a Widget Extension (the same kind of target used for Home Screen widgets). If the project doesn't have one yet:

**File → New → Target → Widget Extension**, and check **"Include Live Activity"**. Xcode generates a stub `ActivityAttributes` struct, an `ActivityConfiguration`, and a `WidgetBundle` to build on.

If the project already has a Widget Extension for regular widgets, the Live Activity can live in that same target — no need to create a second one. Confirm this with the user rather than assuming a new target is required.

In the **app target's** Info.plist (not the extension's):

```xml
<key>NSSupportsLiveActivities</key>
<true/>
```

Without this key, `Activity.request(...)` fails or throws at runtime. It's the single most common setup mistake — always confirm this step first. Only add `NSSupportsLiveActivitiesFrequentUpdates` if the user genuinely needs sub-second updates; it eats into the activity's update budget and most use cases don't need it.

## Step 2: Model ActivityAttributes

`ActivityAttributes` is the "contract" of the Live Activity: what's fixed for the whole lifetime of the activity (the outer struct) and what changes on every update (the nested `ContentState`). This file must be **shared** between the app and the Widget Extension — open it in the File Inspector and check target membership for both.

```swift
import ActivityKit

struct DeliveryAttributes: ActivityAttributes {
    public struct ContentState: Codable, Hashable, Sendable {
        var step: DeliveryStep
        var etaSeconds: Int
        var driverLocation: String
        var progress: Double // 0.0 ... 1.0
    }

    let orderNumber: String
    let restaurantName: String
}

enum DeliveryStep: String, Codable, Sendable {
    case preparing, pickedUp, onTheWay, arriving, delivered

    var displayName: String {
        switch self {
        case .preparing: "Preparing"
        case .pickedUp: "Picked up"
        case .onTheWay: "On the way"
        case .arriving: "Arriving"
        case .delivered: "Delivered"
        }
    }
}
```

Rules that matter when designing `ContentState`:
- **Keep it small.** Push payloads are capped at **4 KB total**, including the `aps` wrapper. If you're tempted to embed a list of items or long strings, store an ID instead and let the app resolve the details — don't put images or large blobs in there.
- Every field must be `Codable`, `Hashable`, and (as of the Swift 6 / strict-concurrency widget template) `Sendable`.
- Think of `ContentState` as one "frame" of the current state, not a history — each update fully replaces the previous one.
- Missing `Sendable` conformance, or wrong target membership, is the most common reason a Widget Extension silently falls back to a placeholder instead of rendering real data.

## Step 3 & 4: UI (Lock Screen + Dynamic Island)

This is the heart of the skill. See `references/activitykit-ui.md` for a complete `ActivityConfiguration` template covering the Dynamic Island regions (`expanded` leading/trailing/center/bottom, `compactLeading`, `compactTrailing`, `minimal`), plus SwiftUI Preview support for fast iteration. Don't skip that file — Dynamic Island layout rules (available space per region, what each state is meant to communicate) aren't obvious and it's easy to write something that compiles but looks broken or gets rejected in App Review.

## Step 5: Start, update, end (local)

From the **main app** (not the extension):

```swift
import ActivityKit

@MainActor
final class DeliveryActivityManager {
    private var current: Activity<DeliveryAttributes>?

    func start(orderNumber: String, restaurant: String) throws {
        guard ActivityAuthorizationInfo().areActivitiesEnabled else {
            throw ActivityError.notAuthorized
        }

        let attributes = DeliveryAttributes(orderNumber: orderNumber, restaurantName: restaurant)
        let initialState = DeliveryAttributes.ContentState(
            step: .preparing,
            etaSeconds: 25 * 60,
            driverLocation: "Restaurant",
            progress: 0.1
        )
        let content = ActivityContent(state: initialState, staleDate: Date().addingTimeInterval(60 * 15))

        current = try Activity.request(attributes: attributes, content: content, pushType: nil)
    }

    func update(step: DeliveryStep, etaSeconds: Int, progress: Double) async {
        guard let activity = current else { return }
        let state = DeliveryAttributes.ContentState(
            step: step,
            etaSeconds: etaSeconds,
            driverLocation: step == .onTheWay ? "In transit" : "Restaurant",
            progress: progress
        )
        // relevanceScore decides which activity wins the top slot when the user has more than one on screen
        let content = ActivityContent(state: state, staleDate: Date().addingTimeInterval(60 * 10), relevanceScore: step == .arriving ? 100 : 50)
        await activity.update(content)
    }

    func end() async {
        guard let activity = current else { return }
        let finalState = DeliveryAttributes.ContentState(step: .delivered, etaSeconds: 0, driverLocation: "Delivered", progress: 1.0)
        await activity.end(ActivityContent(state: finalState, staleDate: nil), dismissalPolicy: .after(.now + 60 * 5))
        current = nil
    }

    enum ActivityError: Error { case notAuthorized }
}
```

Points that commonly cause bugs:
- Always check `ActivityAuthorizationInfo().areActivitiesEnabled` before starting — the user can disable Live Activities per-app or globally in Settings, and `Activity.request` fails silently-ish if you don't guard for it.
- `staleDate` is when the system starts dimming the card to signal "this might be out of date" — set it conservatively rather than omitting it.
- There's a practical limit on simultaneous Live Activities per app. If the user wants several running at once (e.g. multiple deliveries, or in a collection app, several captures being processed in parallel), confirm that scenario explicitly rather than assuming it scales freely — check `Activity<T>.activities` to see what's already running.
- Dismissal policy has three options: `.immediate` removes the card right away, `.default` keeps it visible up to ~4 hours, `.after(date)` gives precise control — useful for showing a final "Delivered!" state briefly before it disappears.
- An activity has a hard ceiling of roughly 8 hours active + 4 hours stale (~12 hours total) before iOS ends it regardless of what your code does — don't build long-running trackers around Live Activities without accounting for this.

---

## Reference files

- `references/activitykit-ui.md` — Full `ActivityConfiguration` template, Lock Screen layout, all Dynamic Island regions with ready-to-adapt code, and SwiftUI Preview setup.
- `references/push-updates.md` — Push-to-start tokens, `pushType: .token`, the APNs payload format for `start`/`update`/`end` events, required headers, a sample server-side sender, and rate-limit behavior.
- `references/interactive-buttons.md` — Adding tappable buttons/toggles to a Live Activity via `LiveActivityIntent`, and where in the layout they're allowed to appear.
- `references/platform-presence-and-design.md` — Every surface a Live Activity reaches beyond the iPhone (Home Screen, Mac menu bar, CarPlay, Apple Watch Smart Stack, visionOS's lack of support), plus Apple's HIG design principles: Dynamic Island concentricity, StandBy's 200% scaling, the purpose of each Dynamic Island size class, Watch-specific layouts via `.supplementalActivityFamilies`/`@Environment(\.activityFamily)`, and Always On Display handling with `@Environment(\.isLuminanceReduced)`.
- `references/gotchas.md` — Common errors and how to diagnose them (activity doesn't appear, Dynamic Island won't expand, updates don't reflect in the UI, push silently dropped, etc.)

Read the relevant reference file as needed by the task — no need to load all of them at once. For a straightforward "build me a basic Live Activity" request, `activitykit-ui.md` alongside this SKILL.md is already enough.

## How to approach the conversation

Users land at very different points in this flow: sometimes they just want to understand the concept, sometimes the app is ready and they only need the Live Activity itself, sometimes they've already built one and are stuck on a specific bug. Figure out where they are before dumping all 5+ steps on them:

- First Live Activity in the project → walk through the full flow (steps 1–5), and ask whether they need server-driven updates before going into push-to-start/APNs.
- An existing, working Live Activity with an incremental request (e.g. "add a cancel button to the expanded Dynamic Island") → go straight to the relevant reference (`interactive-buttons.md`), don't re-explain setup.
- Debugging ("the Dynamic Island doesn't show up") → start from `references/gotchas.md` before rewriting code from scratch.
