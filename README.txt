THUSA — Android cloud build project

WHAT THIS IS
This is a Capacitor project configured to build an Android debug APK using GitHub Actions.
The supplied index.html is copied unchanged into www/index.html.

BUILD FROM YOUR PHONE
1. Sign in to GitHub and create a new repository named thusa-android.
2. Upload the CONTENTS of this ZIP into the repository (not the outer ZIP folder).
   Make sure .github/workflows/android.yml is included.
3. Open the repository's Actions tab.
4. Select "Build THUSA Android APK" and tap "Run workflow" (or wait for the first push build).
5. When the run completes successfully, open that run, scroll to Artifacts, and download
   THUSA-debug-APK. Extract it and install app-debug.apk on your Android phone.

IMPORTANT
- This creates a debug APK for installation/testing, not a signed Google Play release.
- The selected HTML is included exactly as uploaded; this package does not repair or replace
  any features or backend logic in that file.
- The included logo is the existing library logo asset. The newer selected Logo 2 still needs
  to be substituted and adapted into Android launcher icon sizes before release.
- Keep Supabase Row Level Security enabled. Never put a Supabase service-role key in the app.
- For Google Play publication, a signed release AAB, app icons, privacy policy, store listing,
  and Play Console setup are still required.
