TRAVEL AGENT - Android Studio project
=====================================

What this build contains
- Android WebView wrapper for your uploaded TravelDesk HTML.
- App display name: Travel Agent.
- Local-first data persistence using WebView localStorage (offline).
- Existing HTML screens/features retained: Admin, agencies, bookings, vehicles,
  drivers, customers, payments, expenses, reports, theme, profile and receipts.
- Demo login:
    Super Admin password: admin123
    Agency email: island@example.com
    Agency password: demo123

Important limitations / setup
- This is an Android Studio source project, not a compiled/signed APK.
- The original HTML's desktop database, Twilio, Google Drive and auto-update
  integrations depended on window.desktopAPI (Electron desktop bridge).
  This Android adaptation replaces local database operations with localStorage.
- "Both / Online + Offline": offline local storage works now. Multi-device
  shared online sync is NOT active until a secure backend/API is supplied and
  configured. Do not store Twilio secrets in the app. Implement them server-side.
- Google Drive cloud backup and auto-update require their respective Android/
  backend integrations; the current UI explains the fallback.
- For production use, replace demo credentials, implement secure authentication,
  server-side authorization, encrypted backups and a real shared database.

Build APK
1. Install Android Studio (latest stable) and Android SDK Platform 35.
2. Open this folder as a project.
3. Allow Gradle sync to finish.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Debug APK output: app/build/outputs/apk/debug/app-debug.apk

To create a signed release APK:
Build > Generate Signed Bundle / APK > APK, then create/use a keystore.
Keep the keystore and passwords private.
