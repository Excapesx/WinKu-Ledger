<div align="center">

# WinKu Ledger

**A lightweight, offline Android expense tracker that turns payment notifications into a clean ledger.**

![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Language-Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Privacy](https://img.shields.io/badge/Network%20permission-none-555555?style=flat-square)
![Version](https://img.shields.io/badge/Version-v1.0.0-555555?style=flat-square)

</div>

---

WinKu Ledger is a personal, offline bookkeeping app for Android. Its interface follows a provided mobile prototype, restyled with the WinKu F2 brand green (`#0E8A4A`) and a neutral light/dark palette. Automatic bookkeeping listens for payment notifications from supported platforms and records clear transactions without opening the payment app.

## Installation and Auto-Capture Setup

1. Transfer the [WinKu Ledger v1.0.0 APK](https://github.com/Excapesx/WinKu-Ledger/blob/main/delivery/WinKu%E5%B0%8F%E8%B4%A6%E6%9C%AC-v1.0.0.apk) from `delivery/` to your phone and install it. Android 8.0 or newer is required. On first install, allow your file manager to install apps.
2. Open the app, go to **Auto Bookkeeping** at the bottom, choose **Notification Access**, and enable **WinKu Auto Bookkeeping** on the system settings page. If sideloaded apps are restricted, check the app info menu for **Allow restricted settings** first.
3. Under **Background Running and Boot Recovery**, open app info and allow auto-start and background running where your system offers them. If background capture is unstable, set the app to unrestricted under **Battery Optimization**. Labels differ by manufacturer.
4. Return to the app, confirm it shows **Listening for notifications**, and select WeChat, Alipay, or UnionPay QuickPass. Enable each platform's own transaction notifications; if the notification content is hidden, the amount cannot be recovered.
5. Use the payment platforms normally. Capturing a notification does not require opening a transaction page; notifications that clearly indicate a completed payment are recorded directly without popups or focus stealing.

No physical phone was connected to the development environment. The app has been verified on an emulator only and has not yet been validated against real devices, payment app versions, or live notification samples.

## Features

- Background native notification listener with per-platform toggles and re-binding requests after boot, unlock, and updates
- Automatic detection of clear payments, receipts, and refunds, with amounts parsed as integer cents
- Deduplication of repeated notification events while keeping separate events with the same amount
- Ambiguous transfers, multi-amount notices, top-ups or withdrawals, and transaction words in ordinary chats are kept as pending for review instead of guessed
- Notification inbox with original text, prefilled amount, date, and note when reviewing, ignore and cleanup actions, and diagnostic export of the 200 most recent entries
- Manual add, edit, and delete; categories and tags; accounts; transfers between accounts; budgets and goals; reports; recurring rules; light and dark themes; amount hiding
- Official WeChat and Alipay CSV import, generic CSV import, CSV export, and full JSON backup and restore through the system file picker

## Boundaries and Accounting Semantics

- Capturing notifications is not the same as syncing platform statements. Notifications that were never posted, content that was hidden, or notifications that disappeared while the service was interrupted cannot be recovered. The app cannot guarantee zero missed entries or that the system will never stop the service.
- Force-stopping the app, revoking permissions, or vendor background restrictions interrupt capture. After a force-stop, reopen the app to restart the service.
- Rules are conservative inferences and do not connect to WeChat or Alipay personal billing APIs. End-to-end tests used synthetic notifications on an isolated emulator, not real payments or certified payment-app compatibility.
- By default only WeChat and Alipay are monitored; UnionPay QuickPass is optional. Custom package names only save candidate transaction notifications and do not automatically apply generic income/expense rules.
- Refunds are recorded separately under the **Refund** income category. Ordinary transfers out are treated as expenses; loans, reimbursements, and internal transfers can be adjusted in the details view. Top-ups and withdrawals do not guess the matching account.
- Notifications usually do not identify the card actually charged, so automatic entries default to the corresponding platform account. Asset totals on the dashboard are derived from recorded transactions and opening balances, not live platform balances.
- CSV imports deduplicate by official order information. Notifications and official statements often lack a shared order id, so importing overlapping time ranges from both sources may produce duplicates; review the results.
- Recurring rules follow the reference prototype and are generated when the ledger is opened or the month changes; the background listener does not wake on a timer to generate recurring entries.

## Data and Performance

- The app has no network permission. It does not upload notifications or ledger data and contains no ads, analytics SDK, root, accessibility reading, continuous screenshots, polling, or persistent wake locks.
- Notification capture runs in a separate `:collector` process without loading a WebView. The UI reuses the system WebView, so no browser engine is bundled. Capture can continue after the interface is closed.
- Ledger data is stored in a private SQLite database with cross-process safe writes. UI changes are merged on save so they do not overwrite transactions just received from the background.
- Raw notification text is retained for 30 days by default (options: 7, 90, or 365) and capped at 5,000 entries, cleaned up when new notifications arrive or the retention period changes. Ledger entries are not deleted with raw text. Automatic entries include the recognized notification text in their notes and remain with the transaction.
- Ordinary chats are not stored by default. Saving all notifications from selected platforms is optional and may include chat text. All processing is local; the database has no additional application-level encryption.
- JSON backups include the ledger but not the notification inbox or listener settings. Uninstalling or clearing app data removes local data; export a backup first.
- On the emulator, the background collector process measured about 24 MB PSS with zero WebViews. This is not a guarantee for real-device battery use or performance; long-term battery behavior, vendor background policies, and real-notification coverage still require testing on physical devices.

## Build and Verification

Requires JDK 21+, Android SDK 37.2, Build Tools 37, and Gradle 9.8.2. AGP 9.4.1 is used; Kotlin 2.4.21 participates in the build only and is not packaged into the app. Runtime code uses Java and system APIs with no third-party runtime dependencies.

```powershell
# Set sdk.dir in local.properties to your Android SDK path
$env:JAVA_HOME='path\to\jdk'
node .\prepare-assets.mjs
.\gradlew.bat :app:assembleRelease :app:lintRelease
```

Generated interface resources are already committed, so the build works without running `prepare-assets.mjs`. The script regenerates them from the reference directory while leaving the original reference files untouched.

Release signing material for this project lives in `.signing` and is not included in source archives. Keep this directory: future updates under the same package name must use the same signature. Source builds without it fall back to a debug signature and cannot overwrite the published release package.

Tests:

- `tests/ParserTest.java` — 22 notification parsing boundary cases
- `tests/money-test.mjs` — 20 amount-expression cases; WebView and SQLite integration separately verifies that `35+12.5` saves as 47.50 without `eval`
- `LedgerInstrumentation` — 16 SQLite and background data-path assertions covering deduplication, pausing, ambiguous states, concurrent snapshot merging, deletion, and restart persistence
- `tests/device-check.mjs` — emulator end-to-end notification capture, capture after closing the UI, restart recovery, and interface and large-font structure checks
- Android Lint passes for release; notes about the target SDK and intentionally enabled JavaScript remain and are not claimed as zero warnings
- Phone screenshots are available in `delivery/`; the transactions shown are constructed test notifications, not personal data. First launch starts with an empty ledger

`fixture` is a synthetic notification sender for the isolated emulator only; its test package name imitates a supported payment app to test platform filtering. **Do not install the fixture APK on a daily-use phone.** It is not part of the delivered installer. Test databases in `delivery/` contain only synthetic test data and are excluded from the delivered source archive.

## License

Copyright © 2026 [Excapesx](https://github.com/Excapesx). No open-source license is granted for this project at this time; third-party tools and components remain under their respective licenses.
