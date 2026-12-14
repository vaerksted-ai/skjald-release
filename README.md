# skjald-release

Build-only repo for the Skjald desktop installers. It holds no source code.

It checks out **vaerksted-ai/skjald** at a tag, builds the Mac app on both Apple
Silicon and Intel, signs it with the Apple certificate, and attaches the
installers and the update manifest to a draft release in this repo.

Public on purpose: GitHub charges nothing for Actions minutes on public
repositories, including the macOS runners. The signing keys live in this repo's
secret store, which stays private.

## Run a build

Actions, Build Mac installers, Run workflow, give it a tag such as **v0.9.0**.
Both Mac builds take about forty minutes together.

## Values the build needs

Add these under Settings, Secrets and variables, Actions. GitHub never shows a
saved value again after it is saved, so they have to be entered here once.

| Name | Where it comes from |
| --- | --- |
| SKJALD_SOURCE_TOKEN | A token with read access to vaerksted-ai/skjald |
| APPLE_CERTIFICATE | Developer ID Application certificate, exported as .p12, base64 encoded |
| APPLE_CERTIFICATE_PASSWORD | The password set when exporting that .p12 |
| KEYCHAIN_PASSWORD | Any value; it unlocks the temporary keychain on the runner |
| APPLE_ID | The Apple developer account email |
| APPLE_ID_PASSWORD | An app-specific password for that account |
| APPLE_TEAM_ID | The 10-character team identifier |
| TAURI_SIGNING_PRIVATE_KEY | The key that signs app updates, usually in .tauri/skjald.key |
| TAURI_SIGNING_PRIVATE_KEY_PASSWORD | The password for that key |
| SKJALD_RSA_PUBLIC_KEY | The licence key public half |
| SKJALD_GOOGLE_CLIENT_ID | Google calendar sign-in client |
| SKJALD_GOOGLE_CLIENT_SECRET | Google calendar sign-in client |
| SKJALD_MICROSOFT_CLIENT_ID | Microsoft calendar sign-in client |
| SUPABASE_URL | The Skjald Supabase project |
| SUPABASE_ANON_KEY | The same project's anonymous key |

Optional variable: **SKJALD_CLOUD_URL**, defaults to https://cloud.skjald.app.

## Check what is still missing

Actions, Check secrets, Run workflow. It prints set or missing for each name and
never prints a value.
