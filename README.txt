JARVIS ANDROID NATIVE PROJECT
=============================

This is an Android Studio source project, not a prebuilt APK.

Included:
- Existing Jarvis web UI bundled in app/src/main/assets
- Native Android JavaScript bridge: window.AndroidJarvis.openApp(...)
- App launch commands:
  YouTube, WhatsApp, Camera, Chrome, Phone/Dialer, Settings, Maps,
  Gallery/Photos picker, Instagram, Calculator, Free Fire India.
- Free Fire India package ID: com.garena.game.ffi (official Google Play listing).
  Source: https://play.google.com/store/apps/details?id=com.garena.game.ffi

Build:
1. Extract this ZIP.
2. Open the extracted Jarvis folder in Android Studio (Open project).
3. Allow Gradle sync; use JDK 17.
4. Connect Android phone with USB debugging OR use Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Install the generated debug APK on your phone.
6. Allow microphone permission in Android app settings if/when voice capture asks for it.

Voice commands:
- "YouTube kholo"
- "WhatsApp kholo"
- "Camera kholo"
- "Chrome kholo"
- "Phone kholo"
- "Settings kholo"
- "Maps kholo"
- "Gallery kholo"
- "Instagram kholo"
- "Calculator kholo"
- "Free Fire India kholo"

Notes and limitations:
- An app must already be installed and enabled to launch. For missing Free Fire India, the app opens its official Google Play listing.
- Camera opens the camera capture activity. Gallery opens Android's image picker.
- Phone command opens the dialer only; it does not place a call.
- Settings opens Android Settings; Jarvis does not silently change system settings.
- Android may show app chooser or security prompts depending on device/OS.
- This project does NOT yet implement always-on background "Hey Jarvis" wake-word detection. Android requires a separately designed foreground microphone service, notification, runtime permissions and battery-policy handling. Do not assume background listening works in this build.
- No contacts/call-log/SMS permissions are included.
- This project has not been compiled or device-tested here; build it in Android Studio and test on your phone.
