# About NotificationTimeline

**NotificationTimeline** is an automated, private notification history vault for Android. Built with 100% Kotlin, Jetpack Compose, and Material 3, it organizes your incoming alerts into a clean timeline, clusters chat messages, extracts verification codes, and provides actionable insights—all while maintaining an uncompromising **100% offline, zero-telemetry** privacy standard.

---

## Flagship Features

- 🔒 **100% Offline Vault:** Zero internet permissions declared. No accounts, no telemetry, no tracking, and no cloud syncing. All data remains in your local sandbox.
- 💬 **Conversation Grouping:** Automatically groups incoming messages from messaging apps (WhatsApp, Telegram, Instagram, Messages) into organized, expandable chat threads.
- 🔑 **Instant OTP & 2FA Extraction:** Smart on-device regex detects one-time passcodes and verification numbers with instant 1-tap clipboard copying.
- 📊 **Activity Trends & Analytics:** Visual 24-hour bar charts, top notifying app breakdowns, hourly trends, and rich date filters (Today, Yesterday, Custom Range).
- 🛡️ **Biometric Security:** Hardware-backed BiometricPrompt app lock protecting sensitive notification history with fingerprint, face unlock, or screen pattern.
- 📱 **Glance Home Screen Widget:** Jetpack Glance home screen widget providing real-time notification feeds, quick OTP copy, and instant access to your timeline.
- 🔄 **Automated Retention:** Android WorkManager periodic cleanup purging notifications older than 90 days.

---

## Architecture & Technology Stack

- **UI:** Jetpack Compose Material 3 Adaptive Layouts
- **Navigation:** Jetpack Navigation3 with type-safe routing
- **Storage:** Secure local database engine via Android Room & SQLite
- **Asynchronous Execution:** Kotlin Coroutines & StateFlow
- **Background Tasks:** Android Jetpack WorkManager
- **Widget:** Jetpack Glance AppWidget

---

## Developer Contact & Links

- **Developer:** lovelytingy
- **Email:** lovelytingy+notificationtimeline@gmail.com
- **Main App Repository:** [github.com/lovelytingy/NotificationTimeline](https://github.com/lovelytingy/NotificationTimeline)
- **Documentation Repository:** [github.com/lovelytingy/NotificationTimelineDocs](https://github.com/lovelytingy/NotificationTimelineDocs)
- **Hosted Portal:** [lovelytingy.github.io/NotificationTimelineDocs/](https://lovelytingy.github.io/NotificationTimelineDocs/)
