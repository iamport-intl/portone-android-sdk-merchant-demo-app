# PortOne Android SDK merchant demo app

Sample app showing how to integrate the PortOne Android SDK.

## Setup

1. Copy `local.properties.example` to `local.properties` (it is gitignored).
2. Fill in your own PortOne client key and secret key and your JitPack token. The app talks to PortOne's dev environment (`devEnvironment = DEV` in `RequestBodies.kt`), so use a test merchant's keys from that environment.
3. Build and run from Android Studio.

Keys are read from `local.properties` at build time and exposed through `BuildConfig`. Never commit keys to this repository. Signing with the secret key inside the app is for this demo only; a real app does it on its server.
