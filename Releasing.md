
1. A PR raises `app.version` in `gradle.properties`, and `MARKETING_VERSION` / `CURRENT_PROJECT_VERSION`
   in `iosApp/project.yml` with it (`AppVariantsTest` fails otherwise). The minor number is the MVP slice.
   Every PR carries exactly one label (`feature`, `fix`, `dependencies` or `chore`): `labels.yml`
   checks it and `.github/release.yml` groups the release notes by it.
2. Merging it is the release: `release-tags.yml` tags `v<version>` and runs `release.yml`. That
   runs the JVM tests, sends the signed APK to Firebase App Distribution (group `household`) and the
   Release archive to TestFlight, then writes the release notes. Neither build is kept on GitHub.
3. Firebase emails the testers; TestFlight offers the build once Apple has processed it. A version
   uploads once: a broken upload is fixed by a patch release. TestFlight builds expire after 90 days.
4. Patches for the latest minor: fix on `master` first, then cherry-pick into `release/x.y`. When work
   on a new minor starts, cut `release/x.y` for the current one off `master` first; a late cut uses the
   newest `vX.Y.*` tag, never `vX.Y.0`, which would drop patches already released. Merging the patch's version bump there releases it too, but the
   GitHub release is not marked latest. Older minors get no release branch.

The keys live in the repository's **`release` environment**, limited to `master`, `release/*` and the `v*`
tags, so no pull request run reaches them:

| Secret | What it is |
|---|---|
| `HUB_KEYSTORE_BASE64` | the Android release keystore, base64 |
| `HUB_KEYSTORE_PASSWORD`, `HUB_KEY_ALIAS`, `HUB_KEY_PASSWORD` | its password, key alias and key password |
| `FIREBASE_WIF_PROVIDER` | the Workload Identity provider (`projects/<number>/locations/global/workloadIdentityPools/github/providers/homelab`) |
| `FIREBASE_SERVICE_ACCOUNT_EMAIL` | the account the upload acts as, role Firebase App Distribution Admin. It has no key: Google accepts only this repository's runs in the `release` environment as it |
| `FIREBASE_ANDROID_APP_ID` | the Android app's Firebase app ID (`1:…:android:…`) |
| `ASC_PRIVATE_KEY`, `ASC_KEY_ID`, `ASC_ISSUER_ID` | an App Store Connect API key (Admin role: Xcode signs with it) |
| `APPLE_TEAM_ID` | the Apple developer team ID |

Losing the Android keystore means every phone has to uninstall and reinstall the app: keep a copy
outside GitHub.

