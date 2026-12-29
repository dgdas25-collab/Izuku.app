# Izu

## Cloud build (GitHub Actions)
1. Create a new private GitHub repo and push this folder to it (branch: main).
2. Repo Settings > Secrets and variables > Actions > New secret:
   name GEMINI_API_KEY, value = your key.
3. Open the Actions tab, run "Build Izu APK" (or just push).
4. When it finishes, download the artifact izu-debug-apk, unzip, install app-debug.apk on your phone.

## Local build
Add GEMINI_API_KEY=your_key to local.properties, sync in Android Studio, Run.
