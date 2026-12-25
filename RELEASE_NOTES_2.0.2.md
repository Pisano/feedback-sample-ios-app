# Release 2.0.2

Both sample apps (SwiftUI and UIKit) use `PisanoFeedback` **2.0.2**. No app code changes.

- `healthCheck` reports `false` when the survey was already shown and display once blocks it, the same as on Android. Before, it reported `true` while `show` ended with `.displayOnce`.
- From 2.0.1: links that leave the survey open in an in-app browser with a Close button.
- `PISANO_SDK_GUIDE.md` covers iOS 2.0.2, Android 2.0.4, React Native 1.0.1 and Flutter 1.0.2.
