# Where Live Activities show up, and how Apple wants them designed

This file covers two things the core flow doesn't: **all the surfaces** a Live Activity can appear on beyond the iPhone Lock Screen/Dynamic Island, and the **Human Interface Guidelines** expectations for each. Pull this in when the user asks about Apple Watch, CarPlay, Mac, StandBy, Always On Display, or when they want the design reviewed against Apple's guidelines rather than just "does it compile."

## Every surface a Live Activity can reach

A single Live Activity, with no extra code beyond what's already in the main SKILL.md, is surfaced automatically in several places:

- **iPhone/iPad**: Lock Screen, Dynamic Island, and the Home Screen (as a widget-like presentation).
- **Mac**: the menu bar, when the iPhone is nearby/paired.
- **CarPlay**: the Home Screen.
- **Apple Watch** (watchOS 11+ / iOS 18+): the Smart Stack, described in its own section below.
- **visionOS**: **not supported.** If the user's app also targets Apple Vision Pro, be explicit that a request to start a Live Activity from a compatible iPhone/iPad codebase will fail on that platform — this isn't a bug to debug, it's a platform limitation to design around (e.g. fall back to a regular notification).

Two Info.plist keys control this at the app level, both already introduced in the main SKILL.md: `NSSupportsLiveActivities` (required) and `NSSupportsLiveActivitiesFrequentUpdates` (optional — only needed for near-real-time update cadences, since it affects the system's update budget for the activity).

## HIG design principles (iOS/iPadOS)

Apple's Human Interface Guidelines treat Live Activities as visually distinct from ordinary notifications — they're meant to be graphically rich and specific to the content, carrying the app's own color palette and typography rather than looking like a generic system alert.

**Lock Screen**: shares the same ~14pt side margins as notifications. Keep the layout as compact as the content allows, growing in height only when there's genuinely more relevant information to show — don't reserve empty space "just in case."

**StandBy**: the same Lock Screen layout is scaled up roughly 200%. There are two background approaches: let the system extend your background color into a full-screen treatment, or remove your background entirely so the layout sits directly on the device bezel at a slightly larger scale. In low light, the system automatically shifts to a dimmed, red-tinted night mode — this is handled by the system, not something to hand-implement, but it's worth knowing about when a user asks why their carefully chosen colors look different at night.

**Dynamic Island — concentricity**: the single most important layout rule for the Dynamic Island is that content should feel *concentric* with the island's own rounded shape — rounded elements nested with even margins, never touching or "poking" the corners. A rectangular card with square corners jammed into the expanded region is the most common way to make a Live Activity look visually wrong even when it technically compiles and fits.

**Dynamic Island — three size classes, three purposes** (this maps onto the `compactLeading`/`compactTrailing`, `expanded`, and `minimal` regions from `activitykit-ui.md`, but the HIG frames them by intent rather than by API):
- **Compact** — the most commonly seen state. Keep it as narrow as possible while still communicating the one thing that matters right now; its job is to keep the user informed while they're doing something else on the phone, not to be read closely.
- **Expanded** — shown on long-press. More room for detail and for essential controls, but keep element placement roughly consistent with the compact view so the transition feels like a continuation, not a different screen.
- **Minimal** — used when multiple Live Activities are competing for space. Even in this tiny state, the app should keep transmitting live information (a changing icon, a filling ring) rather than falling back to a static logo — a static minimal view reads as "stuck," not "quiet."

## Apple Watch: the Smart Stack (watchOS 11+ / iOS 18+)

This extension is automatic in the sense that a Live Activity already surfaces on a paired Watch without extra entitlements, but there are watch-specific behaviors and opt-in refinements worth knowing.

**Default behavior**: when a Live Activity starts on iPhone, the Smart Stack on the paired Watch automatically raises it to the top. By default, the Watch reuses the iOS `compactLeading`/`compactTrailing` Dynamic Island views for its presentation — so if those views only make sense next to a camera cutout, revisit them once the Watch is in scope.

**Interaction model**: a Watch-relevant update can trigger an alert; if the user is inside another app, a compact view of the activity appears at the bottom of the screen instead of interrupting. Tapping the Live Activity opens a full-screen presentation with an option to open the app on iPhone — or, if the project has its own Watch App, it can be configured to open directly instead by adding the **`Supports Launch for Live Activity Attribute Types`** key to the Watch app target's Info.plist.

**A dedicated Watch layout** (recommended rather than required — without it, the Watch just reuses the phone's compact views, which is often good enough for simple activities):
```swift
ActivityConfiguration(for: DeliveryAttributes.self) { context in
    LockScreenView(context: context)
} dynamicIsland: { context in
    // ...existing Dynamic Island configuration...
}
.supplementalActivityFamilies([.small])
```

Then, inside the view, branch on the watch-specific environment value:

```swift
struct LockScreenView: View {
    let context: ActivityViewContext<DeliveryAttributes>
    @Environment(\.activityFamily) private var activityFamily

    var body: some View {
        switch activityFamily {
        case .small:
            CompactWatchLayout(context: context) // custom, wrist-optimized view
        default:
            FullLockScreenLayout(context: context)
        }
    }
}
```

Design guidance for the `.small` case: be aggressively glanceable — show only what's critical (progress, whether an action is needed) and skip secondary detail entirely rather than shrinking it. If the activity has interactive controls, the HIG's guidance is to expose **at most one** control on the Watch, given how little space there is — pick whichever action matters most (start/pause/resume are the canonical examples), not the full button set from the phone's expanded view.

**Sync behavior**: updates from iPhone to Watch are automatic — there's no separate push token to manage for the Watch specifically, it rides on the same mechanism already covered in `push-updates.md`. That sync is battery-budgeted, though: under limited connectivity, the system prioritizes start/end events and alerts over routine updates, and shows a "last connected" indicator in the Smart Stack so the user knows the displayed state might be out of date. This is worth mentioning to users who report "the Watch shows stale data" — it may be expected behavior, not a bug, if the two devices had a connectivity gap.

**Always On Display (AOD)**: in AOD, watchOS automatically switches to a dark, reduced-luminance appearance. To keep content legible:

```swift
@Environment(\.isLuminanceReduced) private var isLuminanceReduced

var body: some View {
    Text(context.state.step.displayName)
        .opacity(isLuminanceReduced ? 0.6 : 1.0)
}
```

Semantic colors (like `.primary`) already adapt automatically to the color scheme, so they need no extra handling. If the view forces `preferredColorScheme(.light)`, the system still overrides it with the dimmed AOD appearance when the wrist drops — don't fight this by trying to force full brightness/light mode during AOD, since it works against the system's battery-preserving behavior.
