VO DAO VO DINH PHONG - Android wrapper prototype 0.3

Project source for building an installable Android APK (WebView wrapper).
This does not create online/server features; it packages the existing offline HTML demo.

Build APK automatically:
1. Create/sign into GitHub and create a new repository.
2. Upload the contents of this project ZIP to the repository (main branch).
3. Open Actions tab. Workflow Build Android APK runs after upload or can be run manually.
4. Open successful workflow run -> Artifacts -> VoDaoVoDinhPhong-debug-apk -> download ZIP.
5. Extract app-debug.apk on Android, tap it and allow installing apps from that source if Android prompts.

APK is a debug/test build, not Play Store signed.
