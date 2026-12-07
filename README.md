# KeyStage Studio — APK Downloads

This public repository is the download page for Android test builds. The application source remains in the private [KeyStage Studio repository](https://github.com/ParthPantfromPython/KeyStage-Studio).

## Download

Open the [Releases](https://github.com/ParthPantfromPython/KeyStage-Studio-Downloads/releases) page and download the latest `app-debug.apk` asset.

## One-time setup for automated publishing

To let the private source repository publish APKs here:

1. In GitHub, create a fine-grained personal access token.
2. Set **Resource owner** to `ParthPantfromPython`.
3. Under **Repository access**, select only `KeyStage-Studio-Downloads`.
4. Grant **Contents: Read and write** permission, then create the token.
5. Open the private [KeyStage-Studio repository](https://github.com/ParthPantfromPython/KeyStage-Studio) → **Settings → Secrets and variables → Actions**.
6. Add a repository secret named `DOWNLOADS_REPO_TOKEN` and paste the token value.
7. Run the **Android APK** workflow using **Actions → Android APK → Run workflow**.

The workflow will build the APK and publish it as a release asset here. Keep the token private; never put it in source files or commit it.
