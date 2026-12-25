# Feedback iOS SDK (Sample Apps)

Pisano Feedback iOS SDK helps you collect surveys and user feedback in your iOS applications.

> This repository is a **sample app repo**. The **SDK source code is not in this repo**.

**Primary sample for most production-style apps:** use the **UIKit** project **`pisano-ios-sdk-sample-app-uikit`** (App lifecycle, `UIViewController`, storyboard/XML-style UI in Swift). The **SwiftUI** project is an equivalent alternative with the same SDK calls.

## ✅ Sample apps in this repo

- **UIKit (Swift) — recommended baseline**: `pisano-ios-sdk-sample-app-uikit/pisano-ios-sdk-sample-app.xcodeproj`
- **SwiftUI sample**: `pisano-ios-sdk-sample-app/pisano-ios-sdk-sample-app.xcodeproj`

SDK module/product name used by these samples: **`PisanoFeedback`** (version **2.0.2**)

## What the form screen shows

Both sample projects have the same options on the form screen (UIKit: segmented controls, SwiftUI: toggles):

| Option | SDK API |
|--------|---------|
| View mode, custom title, title color / font | `Pisano.show(mode:title:…)` |
| Dismiss on drag (bottom sheet) | `Pisano.show(…, dismissOnDrag:)` |
| Customer as **`PisanoCustomer`**, with a `plan` custom attribute | `show(pisanoCustomer:)` |
| Store review prompt: **SDK asks** / **App asks** | `Pisano.automaticStoreReview`; with "App asks" the app calls `SKStoreReviewController` on the `redirectedToStore` event |
| Event log (`opened`, `feedbackSubmitted`, `redirectedToStore`, `closed (reason)`) | `Pisano.subscribe` |
| Result line | the `show` completion (`CloseStatus`) |
| Request timeout: **30 s** (default) / 5 s / 60 s | `Pisano.requestTimeout` |
| **Track event** button, `sent=true/false` | `Pisano.track` (`Bool` completion) |
| **Show twice** (UIKit): one call opens the survey, the other ends with `.none` (the call whose request comes back first wins, not always the first one) | one survey at a time |
| **Clear**: `Pisano.clear()`, then `boot` again (the SDK forgets the boot settings; without a new `boot` the next show ends with `.none`) | `Pisano.clear()` + `Pisano.boot` |

The calls go through `FeedbackManager.showFlow(…)` → `Pisano.show(…)`. Both apps build in the Swift 6 language mode.

## Pisano Feedback iOS SDK — v2.0.2 Release Notes

- **`healthCheck`** reports `false` when the survey was already shown and display once blocks it, the same as on Android. Before, it reported `true` while `show` ended with `.displayOnce`.
- No API changes. Both Xcode projects resolve **`PisanoFeedback` 2.0.2** via Swift Package Manager.
- Full notes: [pisano-ios 2.0.2](https://github.com/Pisano/pisano-ios/releases/tag/2.0.2).

## Pisano Feedback iOS SDK — v2.0.1 Release Notes

- **Links that leave the survey** (privacy policy, support chat) open in an in-app browser with a Close button, so the user can get back to the app. Before, the page opened inside the survey with no way back.
- While such a page is open the survey does not close itself; it closes when the user closes the page.
- No API changes. Both Xcode projects resolve **`PisanoFeedback` 2.0.1** via Swift Package Manager.
- **CocoaPods:** the CocoaPods Trunk became read-only on December 2, 2026, so it stays on 2.0.0. Use `pod 'Pisano', :git => 'https://github.com/Pisano/pisano-ios.git', :tag => '2.0.1'`, or Swift Package Manager.
- Full notes: [pisano-ios 2.0.1](https://github.com/Pisano/pisano-ios/releases/tag/2.0.1).

## Pisano Feedback iOS SDK — v2.0.0 Release Notes

### What's new in v2.0.0

- **Events:** `Pisano.subscribe` reports `opened`, `feedbackSubmitted`, `redirectedToStore` and `closed` (with the reason) before the `show` completion.
- **One result per call:** once the survey was submitted the result is `.sendFeedback`, however the widget closes.
- **Typed customer:** the customer is passed as `PisanoCustomer` (fixed fields, same as Android) instead of a dictionary, so a misspelled field does not compile.
- **App Store review:** `Pisano.automaticStoreReview = false` leaves the review prompt to your app.
- **Swift 6:** the SDK is built in the Swift 6 language mode; apps in that mode use it without warnings.
- **One survey at a time:** `show()` while a survey is open or about to open ends with `.none` (same rule as Android).
- **`boot` and `track` report a `Bool`;** `CloseStatus` holds only `show` results.
- **`Pisano.requestTimeout` defaults to 30 s** (was 60), the same as Android.
- **Breaking:** minimum iOS 15.0; `boot` / `track` completions take a `Bool`; `CloseStatus` lost `.opened`, `.outside`, `.initSucces` / `.initFailed` and `.healthCheck*`; Swift rename `.surveyPassive` → `.channelPassive`; some results changed.
- Full notes and migration steps: [RELEASE_NOTES_2.0.0.md](./RELEASE_NOTES_2.0.0.md).

## Pisano Feedback iOS SDK — v1.1.0 Release Notes

### What's new in v1.1.0

- **Non-blocking:** `boot`, `healthCheck`, `show` and `track` never block the calling thread (before, they waited for the network round-trip and froze the UI when called on the main thread). Every `completion` is called asynchronously on the main thread.
- **Timeout and cancellation:** `Pisano.requestTimeout` (default 60s); `boot`, `healthCheck`, `show` and `track` return a `PisanoTask` whose `cancel()` ends the call.
- **Logout / user or tenant switch:** `Pisano.clear()` cancels running calls, closes an open survey and removes all SDK data of the session (credentials, caches, cookies, survey web data). Full list: [Logout and User / Tenant Switch](#-logout-and-user--tenant-switch).
- **Security / privacy:** credentials in the Keychain, no cached API responses, isolated cookies and survey web data, privacy manifest included.
- **Swift 6:** public API is clean under strict concurrency.
- **Sample apps:** resolve **`PisanoFeedback` 1.1.0**; deployment target **iOS 15.0** so they build with current Xcode (the SDK itself still supports **iOS 12.0+**).
- **Compatibility:** existing Swift / Objective-C code compiles unchanged. Behaviour changes and known limitations: [RELEASE_NOTES_1.1.0.md](./RELEASE_NOTES_1.1.0.md).

## Pisano Feedback iOS SDK — v1.0.21 Release Notes

### What's new in v1.0.21

- **WebView zoom control (`disable_zoom`):** configurable per channel from Pisano panel; no app API change
- **Keyboard + viewport:** improved bottom sheet keyboard handling; survey scroll stays inside web widget
- **Includes:** bottom sheet `dismissOnDrag`, grabber, and all changes from **1.0.20**
- **Sample alignment:** Xcode projects resolve **`PisanoFeedback` 1.0.21** via Swift Package Manager
- **CocoaPods:** `pod 'Pisano', '~> 1.0.21'` — [cocoapods.org/pods/Pisano](https://cocoapods.org/pods/Pisano)
- **SPM:** pin tag **1.0.21** on `https://github.com/Pisano/pisano-ios.git`

**Breaking changes:** None

---

## Pisano Feedback iOS SDK — v1.0.20 Release Notes

### What's new in v1.0.20

- **Sample alignment:** This repository’s Xcode projects resolve **`PisanoFeedback` 1.0.20** via Swift Package Manager (`Package.resolved`).
- **For integrators on v1.0.17:** Treat **1.0.20** as a **maintenance / patch-level upgrade** on top of the v1.0.17 API: same `Pisano.boot` (required `code`), optional per-call `code` on `show` / `healthCheck`, **no `flowId`**, same `CloseStatus` behaviour for display rate / display once / passive survey paths. **Bump the dependency and rebuild**—no Swift API migration is required when you are already on **1.0.17**.
- **CocoaPods:** use `pod 'Pisano', '~> 1.0.21'`. If **1.0.20** is not yet listed on [cocoapods.org/pods/Pisano](https://cocoapods.org/pods/Pisano), use the latest version shown there or install via **SPM** until the pod is published.

Framework-level commit details: [Pisano/pisano-ios](https://github.com/Pisano/pisano-ios) tags.

---

### Breaking changes (only when migrating from **≤ v1.0.16**)

The following was introduced in **v1.0.17** and **still applies in v1.0.21**.

#### `code` is now required in SDK initialization

You must pass `code` when calling `Pisano.boot(...)`. This is your survey/channel code from the Pisano panel.

```swift
import PisanoFeedback

// Typically in AppDelegate / app startup
#if DEBUG
Pisano.debugMode(true) // optional, recommended during development
#endif

Pisano.boot(appId: "APP_ID",
           accessKey: "ACCESS_KEY",
           code: "YOUR_CODE", // required
           apiUrl: "https://api.pisano.co",
           feedbackUrl: "https://web.pisano.co/web_feedback",
           eventUrl: nil) { status in
    print(status.description)
}
```

#### `flowId` parameter removed

All public APIs now use `code` instead of `flowId`. Update every `show(...)` and `healthCheck(...)` call accordingly.

---

### API Reference (v1.0.21)

#### `Pisano.show()`

```swift
Pisano.show(
    mode: ViewMode = .default,                     // optional — .default or .bottomSheet
    title: NSAttributedString? = nil,              // optional — toolbar title
    language: String? = nil,                       // optional — e.g. "en", "tr"
    pisanoCustomer: PisanoCustomer? = nil,         // optional — customer info
    payload: [String: Any]? = nil,                 // optional — custom key-value data
    code: String? = nil,                           // optional — overrides boot code for this call
    dismissOnDrag: Bool = false,                   // optional — swipe-down dismiss when .bottomSheet
    completion: ((CloseStatus) -> Void)? = nil     // optional — result status
)
```

- **`dismissOnDrag`:** Default `false`. When `true` and `mode` is `.bottomSheet`, swipe-down dismiss is enabled.

- **`code` is optional on `show`.** The `code` you pass to **`Pisano.boot(..., code:)`** is saved as the **default** survey/channel for the SDK session.
- If you **do not** pass `code` to `show` (or you pass **`nil`**), the SDK **always** uses the **`code` from boot**—not some other implicit value.
- If you pass a **non-`nil`** `code` to `show`, that value **overrides the boot `code` for this call only**; the next `show` without `code` goes back to the boot default.

#### `Pisano.healthCheck()`

```swift
Pisano.healthCheck(
    language: String? = nil,                       // optional
    pisanoCustomer: PisanoCustomer? = nil,         // optional
    payload: [String: Any]? = nil,                 // optional
    code: String? = nil,                           // optional — overrides boot code for this call
    completion: ((Bool) -> Void)? = nil            // optional — true if a survey can be shown
)
```

- **`code` is optional on `healthCheck`.** Same rule as `show`: **omit or `nil` → use the `code` from `Pisano.boot`**; **non-`nil` → override for this call only**.

---

### New Features / Behavior Notes

#### Per-call `code` override

If your app shows multiple surveys, pass a `code` per call to be explicit:

```swift
// Uses boot code (from Pisano.boot) — `code` is optional; pass nil explicitly
Pisano.show(code: nil) { status in
    print(status.description)
}

// Overrides with a different survey code for this call only
Pisano.show(code: "ANOTHER_CODE") { status in
    print(status.description)
}
```

#### Display rate limiting (`display_rate`)

The backend may return a `display_rate` value (0–100) for a survey. When the rate check fails, the SDK will **not** show the widget and the `completion` can receive **`.displayRateLimited`**.

#### Display once (`display_once`)

If a survey is configured to show only once per user, subsequent calls can return **`.displayOnce`**, and the widget will not be shown again.

#### Debug mode

Enable verbose SDK logging during development:

```swift
#if DEBUG
Pisano.debugMode(true)
#endif
```

---

### Migration Guide

#### 1) Update dependency

- **SPM**: set version rule to **1.0.21** (or **Up to Next Major** from **1.0.21**) for `https://github.com/Pisano/pisano-ios.git`
- **CocoaPods**:

```ruby
pod 'Pisano', '~> 1.0.21'
```

#### 2) Add `code` to `Pisano.boot(...)` (required)

- Before (≤ 1.0.16): `Pisano.boot(..., code: ...)` was not required / not available.
- After (v1.0.17+): `code` is **required**.

#### 3) Replace `flowId` with `code` in `show(...)`

```swift
// Before
// Pisano.show(flowId: "SOME_FLOW")

// After — explicit survey code for this call
Pisano.show(code: "SOME_CODE") { status in
    print(status.description)
}
// or keep the default from boot (`code` is optional — nil means “use boot code”):
Pisano.show(code: nil) { status in
    print(status.description)
}
```

#### 4) Replace `flowId` with `code` in `healthCheck(...)`

```swift
// Before
// Pisano.healthCheck(flowId: "SOME_FLOW") { ok in ... }

// After
Pisano.healthCheck(code: "SOME_CODE") { ok in
    print("ok=\(ok)")
}
// or omit code to use the default from boot:
Pisano.healthCheck { ok in
    print("ok=\(ok)")
}
```

---

### Summary

| Method | `code` parameter | If you omit `code` (or pass `nil`) |
|--------|------------------|-------------------------------------|
| `Pisano.boot(..., code:)` | **Required** | N/A — boot cannot run without it |
| `Pisano.show(..., code:)` | Optional | **Always** uses the **`code` from `Pisano.boot`** (same session) |
| `Pisano.healthCheck(..., code:)` | Optional | **Always** uses the **`code` from `Pisano.boot`** |
| `Pisano.track(...)` | N/A | Uses current SDK context |

## 📋 Table of Contents

- [Pisano Feedback iOS SDK — v1.1.0 Release Notes](#pisano-feedback-ios-sdk--v110-release-notes)
- [Features](#-features)
- [Requirements](#-requirements)
- [Installation](#-installation)
- [Run the sample apps](#️-run-the-sample-apps)
- [Local credentials (do not commit)](#-local-credentials-do-not-commit)
- [Quick Start](#-quick-start)
- [API Reference](#-api-reference)
  - [CloseStatus](#closestatus)
- [Usage Examples](#-usage-examples)
- [Configuration](#️-configuration)
- [Frequently Asked Questions](#-frequently-asked-questions)
- [Troubleshooting](#-troubleshooting)
- [Smoke tests](#-smoke-tests)
- [Pisano platform: where to get credentials](#pisano-platform-where-to-get-credentials)

## ✨ Features

- ✅ **Feedback widget (web-based UI)**: Widget UI is rendered via web content through the SDK
- ✅ **SwiftUI + UIKit samples**: Same SDK flow — **follow the UIKit app** (`pisano-ios-sdk-sample-app-uikit`) unless you explicitly target SwiftUI
- ✅ **Objective‑C compatibility**
- ✅ **View modes**: Full screen (`.default`) and bottom sheet (`.bottomSheet`)
- ✅ **Health check**: Whether a survey can be shown, without showing it
- ✅ **Customer data**: Provide `pisanoCustomer` and `payload`
- ✅ **Multi-language**: Provide `language`
- ✅ **Custom title**: Provide `NSAttributedString` title
- ✅ **Multi-survey support**: Boot uses a default `code`; `show` / `healthCheck` can override it per call
- ✅ **Events**: `Pisano.subscribe` — opened, submitted, store review, closed (with the reason)
- ✅ **Typed customer**: `PisanoCustomer`
- ✅ **Store review control**: `Pisano.automaticStoreReview`
- ✅ **Swift 6 ready**: completions and event handlers are `@MainActor`, SDK types are `Sendable`

## 📱 Requirements

- **SDK 2.0**: iOS 15.0+ (apps that still support iOS 12–14 can stay on SDK 1.1.0)
- **Sample apps (this repo)**: iOS 15.0+, Swift 6 language mode
- Xcode 16.0+, Swift 5.9+

## 📦 Installation

### Swift Package Manager (recommended)

1. In Xcode: **File → Add Package Dependencies...**
2. Package URL: `https://github.com/Pisano/pisano-ios.git`
3. Version rule: **Up to Next Major** → **2.0.0**
4. Add product **`PisanoFeedback`** to your app target

> Note: This repository’s sample apps are already configured with SPM.

### CocoaPods (optional)

```ruby
platform :ios, '15.0'
use_frameworks!

target 'YourApp' do
  pod 'Pisano', :git => 'https://github.com/Pisano/pisano-ios.git', :tag => '2.0.2'
end
```

The CocoaPods Trunk became read-only on December 2, 2026 and stops at 2.0.0, so `pod 'Pisano', '~> 2.0'` installs 2.0.0. The line above takes 2.0.2 from its git tag.

## ▶️ Run the sample apps

### Open in Xcode

- **UIKit (default path):** open `pisano-ios-sdk-sample-app-uikit/pisano-ios-sdk-sample-app.xcodeproj`
- SwiftUI: open `pisano-ios-sdk-sample-app/pisano-ios-sdk-sample-app.xcodeproj`

### Build from CLI (optional)

UIKit:

```bash
xcodebuild -project "pisano-ios-sdk-sample-app-uikit/pisano-ios-sdk-sample-app.xcodeproj" \
  -scheme "pisano-feedback" \
  -configuration Debug \
  -destination "platform=iOS Simulator,name=iPhone 16 Pro" \
  build
```

SwiftUI:

```bash
xcodebuild -project "pisano-ios-sdk-sample-app/pisano-ios-sdk-sample-app.xcodeproj" \
  -scheme "pisano-feedback" \
  -configuration Debug \
  -destination "platform=iOS Simulator,name=iPhone 16 Pro" \
  build
```

## 🔑 Local credentials (do not commit)

This repo **does not include any API keys**.

To run locally, create `PisanoSecrets.plist` next to the provided example file and fill your own values:

- **UIKit sample (recommended):**
  - copy `pisano-ios-sdk-sample-app-uikit/App/Resources/PisanoSecrets.example.plist` → `PisanoSecrets.plist`
- **SwiftUI sample:**
  - copy `pisano-ios-sdk-sample-app/App/Resources/PisanoSecrets.example.plist` → `PisanoSecrets.plist`

Fill these keys:

- `PISANO_APP_ID`
- `PISANO_ACCESS_KEY`
- `PISANO_CODE` (your survey/channel code from the Pisano panel)
- `PISANO_API_URL`
- `PISANO_FEEDBACK_URL`
- (optional) `PISANO_EVENT_URL`
- (optional, sample apps) `PISANO_LANGUAGE` (e.g. `tr`, `en`)
- (optional, sample apps) `PISANO_DEBUG_LOGGING` (`true` / `false`)

> Keep `PisanoSecrets.plist` **local-only** and do not add it to source control. This repository intentionally does not ship real credentials and is configured to ignore `PisanoSecrets.plist` via `.gitignore`.
>
> If credentials are missing, the sample apps will **not initialize the SDK** (they skip `Pisano.boot(...)`) and log a warning.

## 🚀 Quick Start

### 1) Initialize the SDK (Boot)

You must initialize the SDK before using `Pisano.show(...)`.

Swift:

```swift
import PisanoFeedback

// In AppDelegate
func application(_ application: UIApplication,
                 didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {

    #if DEBUG
    // Pisano.debugMode(true)
    #endif

    Pisano.boot(appId: "YOUR_APP_ID",
               accessKey: "YOUR_ACCESS_KEY",
               code: "YOUR_CODE",
               apiUrl: "https://api.pisano.co",
               feedbackUrl: "https://web.pisano.co/web_feedback",
               eventUrl: nil) { succeeded in
        print("Pisano booted: \(succeeded)")
    }

    return true
}
```

Objective‑C:

```objc
#import <PisanoFeedback/PisanoFeedback-Swift.h>

[Pisano bootWithAppId:@"YOUR_APP_ID"
           accessKey:@"YOUR_ACCESS_KEY"
               code:@"YOUR_CODE"
              apiUrl:@"https://api.pisano.co"
         feedbackUrl:@"https://web.pisano.co/web_feedback"
            eventUrl:nil
          completion:^(BOOL succeeded) {
    NSLog(@"Pisano booted: %d", succeeded);
}];
```

> ✅ **Important**: `appId` and `accessKey` are required **only for `Pisano.boot(...)`**.  
> When you call `Pisano.show(...)` later, you don’t pass `appId` / `accessKey` again.

### About `code` (boot default vs per-call override)

**Single rule to remember:** whatever **`code`** you set in **`Pisano.boot(..., code:)`** is the **default** for the whole app session. On **`Pisano.show`** and **`Pisano.healthCheck`**, if you **leave `code` out or pass `nil`**, the SDK **always** uses that **boot** `code`. It does **not** invent another channel code for you.

- **`Pisano.boot(..., code: ...)`** — **required**; this value is the **default** until you boot again with a different configuration.
- **`Pisano.show(..., code: ...)`** / **`Pisano.healthCheck(..., code: ...)`** — **optional**; **`nil`** (or omitted when the API allows) means **“use the boot `code`”**. A **non-`nil`** string means **“use this survey/channel for this call only”** (override).
- If your app can show **multiple surveys**, it’s best practice to **pass an explicit `code` in each `show(...)`** so it’s obvious which survey each screen opens.

### 2) Show the feedback widget

Basic:

```swift
import PisanoFeedback

// `code` is optional — nil uses the survey/channel code from `Pisano.boot(..., code:)`
Pisano.show(code: nil) { status in
    print(status.description)
}
```

Advanced:

```swift
import PisanoFeedback

Pisano.show(mode: .bottomSheet,
           title: NSAttributedString(string: "We Value Your Feedback"),
           language: "en",
           pisanoCustomer: PisanoCustomer(name: "John Doe",
                                          email: "john@example.com",
                                          phoneNumber: "+1234567890",
                                          externalId: "CRM-12345"),
           payload: ["source": "app", "screen": "home"],
           code: "ANOTHER_SURVEY_CODE") { status in  // optional override; use nil for boot default
    print(status.description)
}
```

Objective‑C (boot default — explicit `code: nil`):

```objc
#import <PisanoFeedback/PisanoFeedback-Swift.h>

[Pisano showWithMode:ViewModeBottomSheet
              title:[[NSAttributedString alloc] initWithString:@"We Value Your Feedback"]
           language:@"en"
     pisanoCustomer:[[PisanoCustomer alloc] initWithName:@"John Doe"
                                                   email:@"john@example.com"
                                             phoneNumber:@"+1234567890"
                                              externalId:@"CRM-12345"
                                        customAttributes:nil]
            payload:@{
               @"source": @"app",
               @"screen": @"home"
           }
               code:nil
         completion:^(enum CloseStatus status) {
    NSLog(@"%@", @(status));
}];
```

Objective‑C (per-call override):

```objc
[Pisano showWithMode:ViewModeBottomSheet
              title:[[NSAttributedString alloc] initWithString:@"We Value Your Feedback"]
           language:@"en"
     pisanoCustomer:[[PisanoCustomer alloc] initWithName:@"John Doe"
                                                   email:@"john@example.com"
                                             phoneNumber:@"+1234567890"
                                              externalId:@"CRM-12345"
                                        customAttributes:nil]
            payload:@{
               @"source": @"app",
               @"screen": @"home"
           }
               code:@"ANOTHER_SURVEY_CODE"
         completion:^(enum CloseStatus status) {
    NSLog(@"%@", @(status));
}];
```

## 📚 API Reference

### CloseStatus

`CloseStatus` is the result of `Pisano.show()`, reported once. `boot`, `healthCheck` and `track` report a `Bool`.

For UI/logging, prefer using `status.description` rather than hardcoding enum case names in your app (case names can change between SDK versions).

### `Pisano.boot()`

Initializes the SDK. The completion reports a `Bool`: `true` when the SDK booted, `false` when boot failed (including no connection) or was cancelled.

Swift signature:

```swift
Pisano.boot(appId:accessKey:code:apiUrl:feedbackUrl:eventUrl:completion:)
```

Objective‑C selector:

```objc
+ (PisanoTask *)bootWithAppId:accessKey:code:apiUrl:feedbackUrl:eventUrl:completion:;   // returns a cancellable task (1.1.0+)
```

### `Pisano.show()`

Displays the widget.

`code` is optional on `show`. **If you omit it or pass `nil`, the SDK always uses the exact `code` you passed in `Pisano.boot(..., code:)`** (the boot default). Pass a non-`nil` string only when you want a **one-off override** for that call.

Swift signature:

```swift
Pisano.show(mode:title:language:pisanoCustomer:payload:code:dismissOnDrag:completion:)
Pisano.show(mode:title:language:pisanoCustomer:payload:code:dismissOnDrag:completion:)   // typed customer (2.0+)
```

Minimal call (explicit optional `code`):

```swift
Pisano.show(code: nil) { status in
    print(status.description)
}
```

Objective‑C selector:

```objc
+ (PisanoTask *)showWithMode:title:language:pisanoCustomer:payload:code:dismissOnDrag:completion:;         // returns a cancellable task
+ (PisanoTask *)showWithMode:title:language:pisanoCustomer:payload:code:dismissOnDrag:completion:;   // typed customer (2.0+)
```

### `Pisano.healthCheck()`

Checks API reachability.

`code` is optional on `healthCheck`. **Omit or `nil` → use the `code` from `Pisano.boot`**; non-`nil` → override for this check only.

Swift signature:

```swift
Pisano.healthCheck(language:pisanoCustomer:payload:code:completion:)
```

Objective‑C selector:

```objc
+ (PisanoTask *)healthCheckWithLanguage:pisanoCustomer:payload:code:completion:;   // returns a cancellable task (1.1.0+)
```

Example (Swift):

```swift
Pisano.healthCheck { ok in
    print("HealthCheck ok: \(ok)")
}
```

Example (Objective‑C):

```objc
[Pisano healthCheckWithLanguage:@"en"
               pisanoCustomer:nil
                      payload:nil
                         code:nil
                   completion:^(BOOL ok) {
    NSLog(@"healthCheck ok=%@", ok ? @"YES" : @"NO");
}];
```

### `Pisano.track()`

Tracks an event. The completion reports a `Bool`: `true` when the server accepted the event, `false` when it was not sent (no boot, no `eventUrl`, no connection, a failed request, or cancelled).

Swift signature:

```swift
Pisano.track(event:payload:pisanoCustomer:language:completion:)
```

Objective‑C selector:

```objc
+ (PisanoTask *)trackWithEvent:payload:pisanoCustomer:language:completion:;   // returns a cancellable task (1.1.0+)
```

### `Pisano.clear()`

Ends the current session (logout, user or tenant switch): cancels running calls, closes an open survey and removes all SDK data of the session. See [Logout and User / Tenant Switch](#-logout-and-user--tenant-switch).

Objective‑C selector:

```objc
+ (void)clear;
```

### `Pisano.subscribe()` (2.0+)

Events of the surveys shown by `show`, delivered on the main thread before the `show` completion. Keep the returned subscription and call `cancel()` to stop.

```swift
let subscription = Pisano.subscribe { event in
    switch event.type {
    case .opened: break
    case .feedbackSubmitted: print("submitted, chat: \(event.hasChat)")
    case .redirectedToStore: print("store review, asked by SDK: \(event.handledBySDK)")
    case .closed: print("closed, reason: \(event.closeReason.rawValue)")
    @unknown default: break
    }
}
```

### `PisanoCustomer` (2.0+)

Typed customer fields; a misspelled field is a compile error instead of data that never arrives.

```swift
let customer = PisanoCustomer(name: "Ada", email: "ada@example.com", phoneNumber: "+90555…",
                              externalId: "CRM-1", customAttributes: ["plan": "gold"])
Pisano.show(mode: .bottomSheet, pisanoCustomer: customer) { status in }
```

### `Pisano.automaticStoreReview` (2.0+)

`true` by default: when a survey redirects to the store review flow the SDK asks for the App Store review prompt. Set it to `false` to do it yourself on the `redirectedToStore` event (`handledBySDK` is `false`).

### 🧵 Threading, Timeout and Cancellation

#### Threading

| | |
|---|---|
| **Calling thread** | Call `boot`, `healthCheck`, `show`, `track` and `clear` from the **main thread** (recommended). |
| **Blocking** | None of them blocks the calling thread. Network requests run in the background, so calling them at app launch does not freeze the UI. |
| **Callback thread** | Every `completion` is invoked **asynchronously on the main thread**, so you can update the UI directly in it. |

#### Timeout

`Pisano.requestTimeout` sets the network timeout, in seconds, for every SDK request. A request fails when the server sends no data for this long. The default is `30` (as on Android); values `<= 0` reset it to the default. It applies to requests started after it is set.

```swift
Pisano.requestTimeout = 15
```

```objc
Pisano.requestTimeout = 15;
```

#### Cancellation

`boot`, `healthCheck`, `show` and `track` return a `PisanoTask`. Keeping it is optional. Call `cancel()` to stop a call you no longer need, for example when the screen that started it is closed. `cancel()` can be called from any thread.

If the call has not finished yet, its network request is cancelled and `completion` is called **once**, on the main thread, with:

| Call | Status on cancel |
|---|---|
| `boot` | `false` |
| `healthCheck` | `false` |
| `show` | `.none` (widget is not shown) |
| `track` | `false` |

If the call has already finished, or `show` has already presented the widget, `cancel()` does nothing. `isCancelled` tells whether the call was cancelled.

```swift
let task = Pisano.healthCheck { isHealthy in
    // Main thread
}
// Later, e.g. in viewWillDisappear:
task.cancel()
```

```objc
PisanoTask *task = [Pisano healthCheckWithLanguage:nil pisanoCustomer:nil payload:nil code:nil
                                        completion:^(BOOL isHealthy) { /* main thread */ }];
[task cancel];
```

#### Known limitations

- `show` has no overall timeout yet: a request that never answers ends only by `Pisano.requestTimeout`, `cancel()` or `clear()`.

### 🔐 Logout and User / Tenant Switch

Call `Pisano.clear()` when a user logs out or when the app switches to another user or tenant (for example another seller in a marketplace app), then call `Pisano.boot(...)` for the new session:

```swift
Pisano.clear()
Pisano.boot(appId: newAppId, accessKey: newAccessKey, code: newCode,
            apiUrl: apiUrl, feedbackUrl: feedbackUrl) { succeeded in /* … */ }
```

#### What `clear()` removes

| Data | Where it is kept | Removed by `clear()` |
|---|---|---|
| Boot credentials (app id, access key, code, URLs) | Memory and Keychain (UserDefaults only if the Keychain is unavailable) | ✅ |
| SDK detail and trigger responses, last used code | Memory and UserDefaults | ✅ |
| "Display once" and display-rate state | UserDefaults | ✅ |
| Cookies set by the Pisano API (session, load balancer) | SDK's own in-memory cookie jar | ✅ |
| API responses | Never stored: requests use an ephemeral session with caching disabled | — |
| Survey web data: device id, "already answered" guard, incomplete surveys | iOS 17+: SDK's own web data store | ✅ everything in that store (cookies, local / session storage, IndexedDB, caches) |
| | iOS 12–16: the app's default web data store | ✅ the survey's localStorage entries on the feedback origin |

`clear()` also ends the session's work in progress:

- Calls still running are cancelled; their `completion` is called once with the cancel status (see [Cancellation](#cancellation)). Their responses are dropped, so they cannot write the previous session's data back.
- An open survey is closed; its `completion` is called once with `.none`.
- A survey shown right after `clear()` waits until the web data removal has finished.

`clear()` never touches the host app's own data: its UserDefaults keys, Keychain items, `HTTPCookieStorage.shared`, URL cache or its own web views.

#### Notes

- **iOS 12–16:** the survey shares the app's default web data store. Only the survey's own localStorage entries are removed, never anything else in that store, because on on-premise installs it can hold the host app's data for the same domain.
- **Reinstall:** iOS keeps Keychain items when an app is deleted, so boot credentials can survive a reinstall. Call `clear()` (or `boot` with the current user's values) on first launch if that matters for your app.
- Call `clear()` from the main thread, like the other SDK calls.

### `Pisano.debugMode()`

Enables SDK debug logs.

Swift signature:

```swift
Pisano.debugMode(_:)
```

Objective‑C selector:

```objc
+ (void)debugMode:;
```

## 💡 Usage Examples

### UIKit

```swift
import UIKit
import PisanoFeedback

final class ViewController: UIViewController {
    @IBAction func showFeedback(_ sender: Any) {
        Pisano.show(mode: .bottomSheet,
                   language: "en",
                   pisanoCustomer: PisanoCustomer(externalId: "USER-123"),
                   code: nil) { status in
            print(status.description)
        }
    }
}
```

### SwiftUI

```swift
import SwiftUI
import PisanoFeedback

struct ContentView: View {
    var body: some View {
        Button("Show Feedback") {
            Pisano.show(mode: .bottomSheet,
                       pisanoCustomer: PisanoCustomer(email: "user@example.com"),
                       code: nil) { _ in }
        }
    }
}
```

## ⚙️ Configuration

### Required Info.plist permissions

If your flows use attachments (camera / photo library), add:

- `Privacy - Camera Usage Description` (`NSCameraUsageDescription`)
- `Privacy - Photo Library Usage Description` (`NSPhotoLibraryUsageDescription`)
- `Privacy - Photo Library Additions Usage Description` (`NSPhotoLibraryAddUsageDescription`)

## ❓ Frequently Asked Questions

### When should I initialize the SDK?

Call `Pisano.boot(...)` once at app startup (or before the first `Pisano.show(...)`).

### Should I use health check?

Yes. It helps you detect network/URL issues before presenting the widget.

## 🔧 Troubleshooting

### “Pisano SDK config is missing …”

- Create `PisanoSecrets.plist` from `PisanoSecrets.example.plist` and fill your keys.

### Bottom sheet not working

- Bottom sheet requires iOS 13+. Otherwise use `.default`.

### Objective‑C import error

- Use `#import <PisanoFeedback/PisanoFeedback-Swift.h>` (not `Feedback`).

## ✅ Smoke tests

Both sample apps include an `XCTest` smoke test that runs:

- `Pisano.boot(...)`
- `Pisano.healthCheck(...)`

If credentials are missing, the test will **skip** (so CI won’t fail).

UIKit:

```bash
xcodebuild -project "pisano-ios-sdk-sample-app-uikit/pisano-ios-sdk-sample-app.xcodeproj" \
  -scheme "pisano-feedback" \
  -configuration Debug \
  -destination "platform=iOS Simulator,name=iPhone 16 Pro" \
  test
```

SwiftUI:

```bash
xcodebuild -project "pisano-ios-sdk-sample-app/pisano-ios-sdk-sample-app.xcodeproj" \
  -scheme "pisano-feedback" \
  -configuration Debug \
  -destination "platform=iOS Simulator,name=iPhone 16 Pro" \
  test
```

## Pisano platform: where to get credentials

The values you use in the SDK (`appId`, `accessKey`, `code`, `apiUrl`, `feedbackUrl`) come from the **Pisano panel**. Use the steps below to create a mobile app and a mobile channel, then copy the right values into your app (e.g. `PisanoSecrets.plist` or `Info.plist`).

Screenshots in this section are included in the repo under [`docs/pisano-platform/`](docs/pisano-platform/) so you can refer to them offline.

### 1. App ID and Access Key (from Profile → Mobile applications)

1. In the Pisano panel, go to **Profile** (or **Applications** / **Mobile applications**).
2. Click **Create Mobile Application** (or **+ Add**).
3. In the dialog:
   - Enter an **Application name** (e.g. "Test App").
   - Under **Bundle Identifiers**, click **+ Add Bundle Identifier** and add the identifiers for each platform you support (e.g. iOS: `co.pisano.yourapp`, Android: `co.pisano.yourapp`).
4. Click **Save**.

After the app is created, its card shows **App ID** and **Access Key** (with copy buttons). Use these in `Pisano.boot(appId:accessKey:...)`.

![App credentials: App ID and Access Key on the app card](docs/pisano-platform/app-credentials.png)

You can edit the app later (e.g. add or change bundle identifiers) via **Edit Mobile Application**.

![Create Mobile Application dialog](docs/pisano-platform/create-mobile-app.png)  
*Create Mobile Application — application name and bundle identifiers.*

![Edit Mobile Application dialog](docs/pisano-platform/edit-mobile-app.png)  
*Edit Mobile Application — application name and bundle identifiers.*

### 2. Code, API URL, and Feedback URL (from Mobile Channels)

1. In the Pisano panel, go to **Mobile Channels**.
2. Create a new channel (**+ Add**) or use an existing one, and complete the required configuration.
3. Click **Deploy** (globe icon) for that channel.
4. In the **Publish Channel Parameters** modal you will see:
   - **Code** — survey/channel code (e.g. `PSN-61s6u79`). Use this as `code` in `Pisano.boot(...)` and optionally in `Pisano.show(...)` / `Pisano.healthCheck(...)`.
   - **Api Url** — base API URL (e.g. `https://api.pisano.com.tr`). Use for `apiUrl` in `Pisano.boot(...)`.
   - **Feedback Url** — feedback widget URL (e.g. `https://web.pisano.com.tr/web_feedback`). Use for `feedbackUrl` in `Pisano.boot(...)`.

The section below these three fields may show **Legacy credentials (App ID / Access Key)**; for the **new SDK structure** (v1.0.17+), use the **Code**, **Api Url**, and **Feedback Url** from the top of this modal, together with the **App ID** and **Access Key** from the mobile application (step 1).

![Publish Channel Parameters: Code, Api Url, Feedback Url](docs/pisano-platform/publish-channel-params.png)
