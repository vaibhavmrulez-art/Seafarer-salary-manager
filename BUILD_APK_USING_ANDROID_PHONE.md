# Build your APK using only an Android phone

This project includes a GitHub Actions workflow that builds the APK online, so you do not need a computer.

1. Download and extract `SeafarerSalaryManager_AndroidProject.zip` on your Android phone (Files app or ZArchiver).
2. In Chrome, sign in to GitHub and create a new repository named `SeafarerSalaryManager`. Choose **Public** or **Private**.
3. Open the new repository, tap **Add file → Upload files**, and upload the *contents* of the extracted project folder. Make sure the `.github/workflows/build-apk.yml` file is included. GitHub may hide dot-folders in some file pickers; if it does, use GitHub's website in Chrome with **Desktop site** enabled and upload the `.github` folder too.
4. Commit the uploaded files.
5. Open the repository's **Actions** tab. If asked, enable workflows.
6. Select **Build Android APK** → **Run workflow** → **Run workflow**.
7. Wait for the run to finish successfully. Open that run, scroll to **Artifacts**, and download `SeafarerSalaryManager-debug-apk`.
8. Extract the downloaded artifact ZIP. Tap `app-debug.apk` to install. If Android asks, allow Chrome or your file manager to install unknown apps.

Notes:
- This creates a debug APK for personal testing, not a Play Store release.
- Keep your GitHub repository private if you do not want the source project publicly visible.
- The app stores your salary records locally on your phone. Use its backup feature regularly.
