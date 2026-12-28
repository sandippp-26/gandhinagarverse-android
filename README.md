# GANDHINAGARVERSE Android Wrapper

A separate Android WebView wrapper for the live GANDHINAGARVERSE website.

## What it does
- Opens https://gandhinagarverse.vercel.app/
- Uses landscape orientation.
- Hides Android status/navigation bars for immersive gameplay.
- Supports HTML fullscreen requests.
- Allows HTTPS navigation only to the configured game host.
- Requests microphone/camera permissions only when a web page asks for them.

## Build
1. Open this folder in Android Studio.
2. Install Android SDK 35 and a JDK 17-compatible Android Studio toolchain.
3. Sync Gradle and build the app.
4. Test on a real Android device, especially WebGL, Supabase sign-in, multiplayer WebSocket, voice permissions, resume/reconnect, and fullscreen behavior.

## Important limitations
- This is a starter source project, not a built or device-tested APK.
- The wrapper loads the live website, so normal website updates do not require a new APK.
- Changes to native Android code, permissions, signing, or wrapper configuration require a new APK.
- Web Push and WebRTC behavior must be tested on target devices; they are not guaranteed by this starter.
- Do not put Supabase service-role keys, private VAPID keys, or other secrets in this app.
- Keep signing keystores and passwords out of Git and out of this repository.
