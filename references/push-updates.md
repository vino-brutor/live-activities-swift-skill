# Remote updates: push-to-start and push-to-update (APNs)

Only go into this flow if the user needs the Live Activity to be driven by a server — either updating while the app isn't in the foreground, or starting without any prior in-app action (e.g. an order placed on the web should show up as a Live Activity on the phone). If everything is driven locally by the app itself (a timer, an on-device classification job), `activity.update(...)` from the main SKILL.md already covers it and this file isn't needed.

## 1. Push-to-update: get a per-activity push token

Request the activity with `pushType: .token`, then listen for the token — it arrives asynchronously after the request, and it can rotate during the activity's lifetime, so treat it as a stream, not a one-time read:

```swift
let activity = try Activity.request(
    attributes: attributes,
    content: .init(state: initialState, staleDate: nil),
    pushType: .token
)

Task {
    for await tokenData in activity.pushTokenUpdates {
        let hex = tokenData.map { String(format: "%02x", $0) }.joined()
        await MyBackendClient.shared.registerActivityToken(hex, activityID: activity.id)
    }
}
```

This token is **specific to this one Live Activity instance** — it's different from the app's regular device push token, and different again from the push-to-start token below. Your backend needs to associate it with whatever entity the activity represents (order ID, ride ID, match ID).

## 2. Push-to-start: launch an activity with no app in the foreground

Register once, early in the app's lifecycle (e.g. at launch, not just when the user places an order), for the **push-to-start token**. This token is tied to the `ActivityAttributes` type, not to a specific activity instance:

```swift
Task {
    for await tokenData in Activity<DeliveryAttributes>.pushToStartTokenUpdates {
        let hex = tokenData.map { String(format: "%02x", $0) }.joined()
        await MyBackendClient.shared.registerPushToStartToken(hex)
    }
}
```

Once your server has this token, it can send a `start` push at any time and the system will create the Live Activity on the device — the app doesn't need to be running.

## 3. APNs payload format

The server (not the app) sends these payloads directly to APNs. All three event types share the same envelope shape.

**Start** (push-to-start — requires `attributes-type` and the full `attributes` set):
```json
{
  "aps": {
    "timestamp": 1753300000,
    "event": "start",
    "attributes-type": "DeliveryAttributes",
    "attributes": {
      "orderNumber": "A-7189",
      "restaurantName": "Tonkotsu Pasadena"
    },
    "content-state": {
      "step": "preparing",
      "etaSeconds": 1800,
      "driverLocation": "Restaurant",
      "progress": 0.1
    },
    "stale-date": 1753301500
  }
}
```

**Update:**
```json
{
  "aps": {
    "timestamp": 1753300600,
    "event": "update",
    "content-state": {
      "step": "onTheWay",
      "etaSeconds": 720,
      "driverLocation": "2nd Avenue",
      "progress": 0.55
    },
    "stale-date": 1753301200,
    "relevance-score": 75,
    "alert": {
      "title": "Your driver is on the way",
      "body": "ETA 12 minutes"
    }
  }
}
```

**End:**
```json
{
  "aps": {
    "event": "end",
    "dismissal-date": 1753303600,
    "content-state": { "step": "delivered", "etaSeconds": 0, "progress": 1.0 }
  }
}
```

Notes that matter for whoever is writing the backend:
- `content-state` has to mirror the Swift `ContentState` field-for-field, same names, same types. It's `Codable` on the Swift side but loose JSON on the server side — there's no compile-time check connecting them, so a typo or a mismatched case fails silently (the push is accepted, nothing changes on screen).
- `attributes-type` (only for `start`) must match the Swift type name **exactly**, or the system can't figure out which `ActivityAttributes` to decode the payload into.
- `relevance-score` (0–100) decides which of the user's several simultaneous Live Activities gets the top slot — higher wins.
- `stale-date` / `dismissal-date` are Unix timestamps, not ISO strings.
- Hard limit: **4 KB total payload**, including the `aps` wrapper. Going over doesn't crash anything — it just gets rejected (typically a `413 PayloadTooLarge` response from APNs), so if `ContentState` is even moderately rich, keep an eye on payload size rather than assuming it'll fit.

## 4. Required APNs headers

- `apns-topic`: `<your-bundle-id>.push-type.liveactivity`
- `apns-push-type`: `liveactivity`
- `apns-priority`: `10` for immediate delivery, `5` if it can be throttled
- `apns-expiration`: a short Unix timestamp window (e.g. now + 60s) — stale pushes aren't useful for a live UI
- `authorization`: `bearer <token-based JWT signed with your .p8 key>`

## 5. Minimal Python sender (for prototyping/testing)

```python
import time
import jwt   # PyJWT
import httpx

def build_provider_token(team_id: str, key_id: str, p8_path: str) -> str:
    with open(p8_path) as f:
        private_key = f.read()
    return jwt.encode(
        {"iss": team_id, "iat": int(time.time())},
        private_key,
        algorithm="ES256",
        headers={"kid": key_id},
    )

def send_live_activity_push(push_token: str, bundle_id: str, payload: dict, token: str):
    url = f"https://api.push.apple.com/3/device/{push_token}"
    headers = {
        "apns-topic": f"{bundle_id}.push-type.liveactivity",
        "apns-push-type": "liveactivity",
        "apns-priority": "10",
        "apns-expiration": str(int(time.time()) + 60),
        "authorization": f"bearer {token}",
    }
    with httpx.Client(http2=True) as client:
        response = client.post(url, headers=headers, json=payload)
        response.raise_for_status()
```

APNs requires HTTP/2, so make sure whatever HTTP client the backend uses supports it (most modern ones do). Use `api.development.push.apple.com` while testing against a debug build, and `api.push.apple.com` for TestFlight/App Store builds.

## 6. Rate limits and throttling

Apple throttles push updates — this isn't a channel for sub-second polling (e.g. a live-updating stopwatch). For anything that changes very frequently, compute it locally in the UI instead of pushing every tick — a `Text(timerInterval:)`-style countdown driven by a fixed end date, updated purely by the system clock, is both cheaper on battery and immune to throttling. Reserve pushes for state transitions that genuinely originate on the server (status changed, new ETA calculated), not for continuous ticking.

## 7. Testing without a real server

- **Local push simulation**: `xcrun simctl push <device-id> <bundle-id> payload.json` sends a push to the Simulator without needing a real APNs round-trip — good for validating the JSON shape and that the UI updates correctly.
- **Xcode's drag-and-drop APNs file**: save a `.apns` JSON file (same shape as above, plus a `"Simulator Target Bundle"` key) and drop it onto a running Simulator window.
- Push-to-start and remote updates both require a **physical device** for real end-to-end testing — the Simulator can't receive genuine remote pushes from Apple's servers.
