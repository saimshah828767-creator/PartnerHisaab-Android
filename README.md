# Partner Hisaab Android project

This wraps the supplied Partner Hisaab HTML file in a basic Android WebView app.

## Build APK using GitHub Actions
1. Create a **new private GitHub repository** named `Partner-Hisaab-App`.
2. Upload the contents of this ZIP (not the ZIP itself) to the repository's `main` branch.
3. Open the repository's **Actions** tab and run **Build Partner Hisaab APK** (or wait for the push build).
4. Open the completed workflow run, scroll to **Artifacts**, and download `Partner-Hisaab-debug-apk`.
5. Extract the downloaded artifact ZIP; install `app-debug.apk` on Android. If prompted, allow installation from that source.

## Important security note
The supplied HTML currently checks the two allowed partner emails in browser-side JavaScript and stores configuration in local browser storage. That is **not sufficient security by itself**: users can inspect or modify client-side code/storage. Real enforcement must be configured in Supabase Auth and database Row Level Security (RLS), with only the two partner accounts authorized. Do not put a Supabase service-role key in this app. APK packaging does not make client-side checks secure.

The HTML also depends on the Supabase JavaScript CDN and internet access. The app therefore needs an internet connection for Supabase login/cloud sync.


## Simplified shared-account setup
Both partners can sign in using the same Gmail account. Expand One-time app setup to enter Supabase Project URL, anon/publishable key, and shared Gmail, then Save Setup. Both phones must use the same Supabase project/login for synchronization. Backend setup and credentials are not bundled.
