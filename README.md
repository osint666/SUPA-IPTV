# SUPA IPTV — Stage 1

Native Android starter project using Kotlin, Jetpack Compose and AndroidX Media3.

## Stage 1 includes
- Dark streaming-app home screen foundation.
- Home navigation labels and category cards.
- Responsive Compose layout foundation for phones and Android TV.
- Android TV launcher intent.
- Media3 ExoPlayer dependencies for the later player stage.
- GitHub Actions workflow that builds and uploads a debug APK.

## Not implemented yet
- M3U/M3U8 playlist parsing and importing.
- Actual channel catalogue or sports feeds.
- Video playback screen.
- XMLTV / EPG.
- Movies/series metadata and local media browser.
- Favourites/history persistence.

Only add streams and media that you are authorized to access.

## Build locally
1. Install Android Studio and JDK 17.
2. Open this folder in Android Studio.
3. Let Gradle sync.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).

## Build with GitHub Actions
1. Create a GitHub repository named `SUPA-IPTV`.
2. Upload the contents of this ZIP to the repository root (not the ZIP itself).
3. Ensure `.github/workflows/build.yml` is present.
4. Open the Actions tab.
5. Select `Build SUPA IPTV APK`.
6. Press `Run workflow` or push a commit to `main`.
7. When the run succeeds, open it and download the `SUPA-IPTV-debug-apk` artifact.
8. Extract the downloaded artifact ZIP; it contains `app-debug.apk`.

## Package
`com.supaiptv.app`

## Build configuration
- Android Gradle Plugin: 8.13.2
- Gradle: 8.13
- Kotlin: 2.2.20
- Compile SDK: 36
- Minimum SDK: 23
- AndroidX Media3: 1.11.1
