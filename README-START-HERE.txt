FAF DRIVE ANDROID V4 ALPHA
===========================

This is the first native Android project scaffold based on your V3.3 HTML app.
It includes:
- Your existing FAF Drive dashboard, embedded as the app's local screen.
- An Android foreground location service with an ongoing notification.
- GPS breadcrumbs saved by Android while the screen/app is in the background.
- A JavaScript bridge that imports those breadcrumbs when the dashboard is active.
- A daily map clear action that keeps job earnings and shift history.

IMPORTANT: This is a developer test build source project, NOT an installable APK.
It has not been compiled or road-tested on your Pixel 8 yet. Android Studio / Android SDK
is required to build and install it. Android may still require the user to grant location
permissions and allow background/foreground location operation. Test safely while parked
before relying on it for paid work.

Build:
1. Install Android Studio on a Windows, Mac or Linux computer.
2. Open this folder as an existing project.
3. Let Gradle sync and install Android SDK Platform 35 if prompted.
4. Connect the Pixel 8 with USB debugging enabled.
5. Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Install the debug APK on the Pixel and grant location + notification permissions.

Before a real shift test, verify:
- GPS notification remains visible when switching to each delivery app.
- Mileage against the vehicle odometer over a known route.
- Recovery after force-closing/reopening the app and after a phone reboot.
- Battery use and Android battery optimisation settings.

Data migration:
The existing V3.3 localStorage data is browser data. This alpha embeds the dashboard in
a new app WebView, so Chrome's existing data will not automatically appear inside it.
Export your V3.3 jobs CSV and keep the original app/site until migration and backup/import
are implemented and verified.

Known next engineering steps:
- Add native permission-result handling and explicit foreground-service start gating.
- Add an in-app data export/import backup for full jobs/tips/shifts/settings migration.
- Implement robust location-gap reconstruction and duplicate protection after process death.
- Add date selector for route history and map-only deletion confirmation.
- Test on Pixel 8 / Android 17, including Android background restrictions.
- Prepare app signing, privacy policy, data safety declaration and Play Store release.
