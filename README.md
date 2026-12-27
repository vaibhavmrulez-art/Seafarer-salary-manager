# Seafarer Salary Manager (Android)

A single-user personal salary tracker. It records salary payments, dates, notes, expected annual sailing income, pending salary, monthly expenses and savings. Data is stored locally in the app's WebView storage on the device; it is not synced to a bank, employer, or cloud account.

## Build an APK with Android Studio
1. Install the latest stable Android Studio on a Windows, Mac, or Linux computer.
2. Open this `SeafarerSalaryManager` folder in Android Studio.
3. Allow Gradle sync and install the Android SDK platform requested by the project (API 35).
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. When the build completes, click **Locate**. The APK is normally at `app/build/outputs/apk/debug/app-debug.apk`.
6. Transfer the APK to your Android phone and install it. You may need to allow installation from that file manager.

## Important
- This ZIP is the Android Studio source project, not a precompiled APK.
- Default figures are sample starting values based on details previously discussed; edit them in Settings.
- Salary pending is an estimate: expected annual salary less the payment entries you record. If you receive partial salary, record each actual payment.
- Keep regular backups using **Settings > Download backup**. Clearing app data or uninstalling may erase local records.
