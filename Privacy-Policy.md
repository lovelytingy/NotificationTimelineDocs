# Privacy Policy for NotificationTimeline

**Application:** NotificationTimeline (`com.lovelytingy.NotificationTimeline`)  
**Effective Date:** November 20, 2026  
**Last Updated:** December 2, 2026  
**Developer Contact:** lovelytingy+notificationtimeline@gmail.com  

---

## 1. Executive Summary & Privacy Guarantee

NotificationTimeline is built on an uncompromising **zero-telemetry, 100% on-device architecture**. Your notifications, text messages, verification codes, and personal analytics belong exclusively to you. **No data ever leaves your physical Android device.**

---

## 2. Five Core Architectural Privacy Standards

### 1. Zero INTERNET Permission
The `android.permission.INTERNET` permission is completely omitted from our `AndroidManifest.xml`. The Android OS kernel strictly prevents NotificationTimeline from creating network sockets, initiating HTTP/HTTPS requests, or transmitting any data over Wi-Fi or cellular networks.

### 2. Zero Tracking, Analytics, or Telemetry SDKs
NotificationTimeline contains **no tracking, telemetry, or advertising SDKs**:
- ❌ No Firebase Analytics
- ❌ No Firebase Crashlytics
- ❌ No Google AdMob or advertising identifiers
- ❌ No third-party data broker SDKs

Your device metrics, usage patterns, and notification interactions are completely unmonitored.

### 3. No Mandatory Account Registration
NotificationTimeline does not require account creation, login, email addresses, phone numbers, or passwords. You enjoy instant, completely anonymous access to every feature from the moment the app is launched.

### 4. No Cloud Backups or Sync by Default
We operate zero cloud servers and zero automatic cloud synchronization. Automated Android cloud backups of local app data are explicitly disabled via `data_extraction_rules.xml` and `backup_rules.xml`. You retain total data sovereignty with optional, user-initiated manual `.ntbackup` (optionally AES-GCM passphrase-encrypted ZIP bundling JSON + attached images), JSON, or CSV exports using Android's native Storage Access Framework (SAF).

### 5. Transparent Local Data Storage & Automated Retention
All notifications (titles, content, edit/recall revisions, attached images, personal notes, reminder timestamps, muted channel lists, package names, and alert flags) are saved exclusively inside your device's isolated application sandbox. Storage is transparently maintained by an automated 90-day retention cleanup worker (WorkManager) that also removes orphaned image files, recycle bin recovery, and 1-tap database wipe tools.

---

## 3. Android System Permissions & Justification

| Permission | Type | Purpose |
| :--- | :--- | :--- |
| `BIND_NOTIFICATION_LISTENER_SERVICE` | System Special Access | Intercepts status bar notifications on-device to log timeline history, cluster conversations, extract verification codes, and display trends. |
| `POST_NOTIFICATIONS` | Runtime (Android 13+) | Displays ongoing foreground service alerts and optional local reminder notifications you schedule on saved alerts. |
| `RECEIVE_BOOT_COMPLETED` | Normal | Restarts the background listener service upon device reboot. |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Special (Optional) | Exempts background logging from aggressive OEM task-killers for 24/7 reliability. |
| `USE_BIOMETRIC` / `USE_FINGERPRINT` | Normal | Authenticates vault unlock via Android's hardware-backed `BiometricPrompt`. Biometrics are processed entirely by the OS; the app never accesses raw biometric data. |

---

## 4. On-Device OTP, Tracking & Transaction Extraction

NotificationTimeline provides automated detection for One-Time Passwords (OTPs), two-factor authentication codes, package tracking numbers, currency transaction amounts, and email snippets. Extraction is performed strictly on-device using local regular expression pattern matching. Notification contents are never analyzed by external AI services or cloud APIs.

---

## 5. User Rights & Data Deletion

You retain full control over your stored history:
- **Individual Deletion:** Swipe left on any card to move it to the Recycle Bin.
- **Recycle Bin Purge:** Permanently empty or restore deleted alerts at any time.
- **Complete Wipe:** Tap *"Clear All Data"* in Settings to erase all stored history instantly.
- **Uninstallation:** Uninstalling the app permanently purges all app database tables and private sandbox files from your device.

---

## 6. Children's Privacy

Because NotificationTimeline operates strictly offline without network access, we do not collect or solicit personal data from anyone, including children under the age of 13.

---

## 7. Contact Information

If you have questions, feedback, or concerns regarding your privacy:
- **Support Email:** lovelytingy+notificationtimeline@gmail.com
- **Hosted Policy:** [lovelytingy.github.io/NotificationTimelineDocs/privacy-policy.html](https://lovelytingy.github.io/NotificationTimelineDocs/privacy-policy.html)
