# UI: Lock Screen and Dynamic Island

All of this goes in the Widget Extension target (not the main app), typically in a file like `DeliveryLiveActivity.swift`.

## Full ActivityConfiguration

```swift
import ActivityKit
import WidgetKit
import SwiftUI

struct DeliveryLiveActivity: Widget {
    var body: some WidgetConfiguration {
        ActivityConfiguration(for: DeliveryAttributes.self) { context in
            // Lock Screen / banner UI
            LockScreenView(context: context)
                .activityBackgroundTint(Color.black.opacity(0.85))
                .activitySystemActionForegroundColor(.white)

        } dynamicIsland: { context in
            DynamicIsland {
                // Expanded (long-press / tap-and-hold on the island)
                DynamicIslandExpandedRegion(.leading) {
                    Label(context.attributes.restaurantName, systemImage: "bag.fill")
                        .font(.caption.bold())
                }
                DynamicIslandExpandedRegion(.trailing) {
                    Text(etaText(context.state.etaSeconds))
                        .font(.caption.monospacedDigit())
                }
                DynamicIslandExpandedRegion(.center) {
                    Text(context.state.step.displayName)
                        .font(.headline)
                }
                DynamicIslandExpandedRegion(.bottom) {
                    ProgressView(value: context.state.progress)
                        .progressViewStyle(.linear)
                        .tint(.orange)
                }
            } compactLeading: {
                // Island collapsed, left side (near the camera)
                Image(systemName: "bag.fill")
                    .foregroundStyle(.orange)
            } compactTrailing: {
                // Island collapsed, right side
                Text(etaText(context.state.etaSeconds))
                    .monospacedDigit()
            } minimal: {
                // Shown when 2+ Live Activities from different apps compete for the island
                Image(systemName: "bag.fill")
                    .foregroundStyle(.orange)
            }
            .widgetURL(URL(string: "delivery://order/\(context.attributes.orderNumber)"))
            .keylineTint(.orange)
        }
    }

    private func etaText(_ seconds: Int) -> String {
        "\(max(1, seconds / 60))m"
    }
}

struct LockScreenView: View {
    let context: ActivityViewContext<DeliveryAttributes>

    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            HStack {
                Image(systemName: "bag.fill")
                    .font(.title2)
                    .foregroundStyle(.orange)
                VStack(alignment: .leading) {
                    Text(context.attributes.restaurantName)
                        .font(.headline)
                    Text("Order #\(context.attributes.orderNumber)")
                        .font(.caption)
                        .foregroundStyle(.secondary)
                }
                Spacer()
                Text(etaText(context.state.etaSeconds))
                    .font(.title3.monospacedDigit())
            }
            ProgressView(value: context.state.progress) {
                Text(context.state.step.displayName)
                    .font(.caption)
            }
            .tint(.orange)
        }
        .padding()
    }

    private func etaText(_ seconds: Int) -> String {
        "\(max(1, seconds / 60)) min"
    }
}
```

## What each Dynamic Island region is for

| Region | When it shows | Layout rules |
|---|---|---|
| `expanded` (leading/trailing/center/bottom) | User taps and holds the island | More room, but still compact — think small card, not a full screen. Roughly 160pt of total height budget. `bottom` is the widest region. |
| `compactLeading` | Island collapsed, left side (next to the camera) | Very tight — icon or 1-2 short characters. Roughly 44pt wide. |
| `compactTrailing` | Island collapsed, right side | Same tight budget as `compactLeading`. |
| `minimal` | Two Live Activities from different apps are competing for the island at once | Only a single glyph/icon fits. Always implement this — skip it and the system may just not show anything for your activity in that situation. |

Rules that cause compile errors or visual rejection:
- **Never** use `NavigationView`, scrollable `List`/`ScrollView`, or anything relying on complex gestures inside a Live Activity — the system restricts interactivity to simple taps, plus `Button`/`Toggle` backed by App Intents (see `interactive-buttons.md`) or navigation via `Link`/`widgetURL`.
- Use fixed, high-contrast colors. The Lock Screen can sit over light or dark wallpapers — test both.
- `context.state` is the current dynamic `ContentState`; `context.attributes` is the fixed data set at creation. Mixing these up (e.g. reading a value from `attributes` that was meant to update) is a very common bug — see `gotchas.md`.
- `.widgetURL(...)` (outside the Dynamic Island) or `Link(destination:)` (inside it) is how tapping the activity opens the app — without one of these, taps do nothing.
- The widget extension process has roughly a 30 MB memory ceiling. Loading full-resolution images or large data structures inside the Live Activity view can crash it silently — keep assets small (SF Symbols are effectively free) and resolve heavy content in the main app instead.

## SwiftUI Previews for Live Activities

`ActivityViewContext<T>` can't be constructed directly, which makes ordinary previews awkward. Use the dedicated Live Activity preview macro instead, backed by static example data on your attributes/state types:

```swift
extension DeliveryAttributes {
    static var preview: DeliveryAttributes {
        DeliveryAttributes(orderNumber: "A-7189", restaurantName: "Tonkotsu Pasadena")
    }
}

extension DeliveryAttributes.ContentState {
    static var preparing: DeliveryAttributes.ContentState {
        .init(step: .preparing, etaSeconds: 1800, driverLocation: "Restaurant", progress: 0.1)
    }
    static var onTheWay: DeliveryAttributes.ContentState {
        .init(step: .onTheWay, etaSeconds: 480, driverLocation: "2nd Avenue", progress: 0.7)
    }
}

#Preview("Notification", as: .content, using: DeliveryAttributes.preview) {
    DeliveryLiveActivity()
} contentStates: {
    DeliveryAttributes.ContentState.preparing
    DeliveryAttributes.ContentState.onTheWay
}
```

Suggest this pattern to the user even if they didn't ask for it — it makes iterating on the visual design much faster than rebuilding and running the app on a device every time.
