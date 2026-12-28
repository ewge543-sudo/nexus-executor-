# NEXUS EXECUTOR X — Android starter project

This project provides a mobile-friendly local scripting editor with JavaScript execution and Lua execution through the Fengari runtime.

## Build an APK using only your Android phone

This project includes a GitHub Actions workflow that builds an APK in the cloud.

1. Download and extract `NEXUS_EXECUTOR_X_Android_Project.zip` on your phone.
2. In your mobile browser, create a GitHub account or sign in at github.com.
3. Create a **public or private repository** named `NexusExecutorX`.
4. Upload the **contents** of the extracted project into the repository's main/root folder. Make sure `app/`, `build.gradle`, `settings.gradle`, and `.github/` are at the repository root.
5. Open the repository's **Actions** tab. If prompted, enable workflows.
6. Select **Build NEXUS APK**, tap **Run workflow**, then confirm.
7. Wait for the workflow to finish successfully. Open that completed run and find **Artifacts** near the bottom.
8. Download `nexus-executor-x-debug-apk`. Extract the downloaded artifact ZIP; inside is `app-debug.apk`.
9. Tap `app-debug.apk` to install. Android may ask you to allow your browser or file manager to install unknown apps. Only install APKs you built and trust.

## Notes
- The app executes scripts inside its own editor environment. It does not inject into, modify, or bypass protections in arbitrary games.
- Compatibility with a game requires that game's official modding API, plugin system, or an explicitly permitted browser userscript environment.
- JavaScript runs locally. The Lua runtime is downloaded from jsDelivr the first time Lua is used, so Lua needs internet access for that initial load.
- This workflow produces a debug APK for testing, not a Play Store release.
