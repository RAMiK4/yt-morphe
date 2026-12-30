# Maintaining

## Release

1. **Source APK**: the original YouTube APK (arm64, full APK) is attached to the draft release `source`. Replace it when a new YouTube version is supported. Do not delete or publish this draft.
2. **Actions → Release YT Morphe → Run workflow**
   - `rlx`: `release` (latest RLX Patches release), a release tag such as `v2.4.6`, or a branch of RLX Patches (test builds only)
   - `publish`: check it for a release. Unchecked (the default) builds a test APK into the run's *Artifacts* only
   - `update_preview` (test builds): the APK offers the latest release, to see the update dialog
   - `r2_test` (test builds, with `update_preview`): the APK and its update info are uploaded to R2 as test files (`apk/test_*`, `updates/*-test.json`) and the APK checks those; the next published build removes them

The changelog of a published release is generated again, without a new build, with **Actions → Update release notes** (`tag`: empty for the latest release): the files table stays, the in-app changelog is replaced if the update info is still the one of that release.

Each published build removes the older releases at its end: the newest 3 published releases stay (the new one and the two before it); older ones are removed with their tags, and so are the tags of releases removed by hand. Drafts such as `source` are never touched. To remove them at another time or keep another number: **Actions → Remove old releases** (`keep`).

Every published build becomes the latest release. The workflow builds [RLX Patches](https://github.com/RAMiK4/rlx-patches) from source with the additions in `extras/` (update checker, experimental notice), patches the source APK with the patches RLX Patches enables by default, writes the patched APK again smaller (`scripts/shrink_apk.py`: Morphe CLI compresses the patched DEX files at its fastest level; the same files, signed again with the same key), verifies package name and signature, uploads the APK to R2, publishes the release (links to the APK on R2) and updates `updates/*.json` for the in-app update check. RLX Patches already has the settings, theme colors, icons, voice-over translation and Save to device, so the mod adds none of these.

Everyone gets one version of the app, with the package name of Morphe. The owner uses a clone, `com.hiby.music` (file `..._Mod_BBK_Clone.apk`): Android versions of BBK phones turn on features for that package name. Morphe MicroG allows it since Morphe Patches 2.9.0-dev.3 (`ROM_PACKAGE_NAMES` in `MicroGSupportPatch.kt`).

- Published builds: the clone is in the *Artifacts* of the run (`bbk-clone`, kept 30 days), not in the release, on R2 or in the update info. It has no update check.
- Test builds of RLX Patches are the clone. Test builds of Morphe Patches (input `morphe`) and of the update dialog (`update_preview`, `r2_test`) have the package name of Morphe.

| Update info | File | Package | Theme colors |
|---|---|---|---|
| `morphe` | `YouTube_Morphe-v<YouTube>_RLX-v<RLX>_Mod.apk` | `app.morphe.android.youtube` | All in-app themes, Modern Dark #0F0F0F / Soft Light #F0F0F0 by default (`rlx/defaults.json` of RLX Patches) |

Test builds add the build number: `..._RLX-v<RLX>-b<build>_Mod.apk`. Release tags are `v<YouTube>-rlx<RLX>-p<Morphe>-b<build>` (earlier releases: `v<YouTube>-p<Morphe>-b<build>`).

The changelog is generated from the Morphe changelog included in RLX Patches (YouTube only), for the Morphe version RLX Patches is based on, newest first: a stable version lists the new features of its own section; a dev version lists the new features of all dev versions since the last one released here, followed by those of the stable version before them when that one was not released either. Morphe features that do not apply to the mod are listed in `notes/skipped-features.md` and left out. Fixes are not listed: the notes always end with the heading `🔧 Other improvements` alone. The release notes start with the reminder to install the downloaded APK; the app shows its own note in the app language, and the two headings in the app language too. Only when a release skips versions (such as the first dev build after a stable one), important features of the skipped versions can be added under `## <Morphe version>` in `notes/extra-features.md`; they are listed after the Morphe new features of that version. The release notes and the in-app dialog show three headings: `✨ New features`, `🌟 Mod features` (`notes/mod-features.md`, in every release) and `🔧 Other improvements`; the release notes then add the RLX Patches line and the files. The app shows the headings in its own language. Release notes use `##` headings (GitHub draws a thin rule under them), the in-app dialog shows each title bold with a thin rule under it. Optional translations for the in-app dialog: `changelog/<language>.md` whose first line is `<!-- <Morphe version> -->`.

## 4PDA post

`notes/4pda-post.txt` is the post for the 4PDA topic, updated for each release (YouTube and patches versions, What's new, links).

- An empty line after each `[spoiler=...]` title
- No empty line between two spoilers: the next one starts on the line of `[/spoiler]` (`[/spoiler][spoiler=★ Особенности мода »]`, `[/spoiler][spoiler=⊕ Помощь »]`)
- Download: one line for the app, followed by one empty line for its file (the attachment is added on 4PDA, after the upload), then the note on the themes (and where to change them) and one empty line; the *Mod information* spoiler starts on the next line
- Credits: `[i]» powered by[/i] [b]Morphe[/b] & [b][URL=https://github.com/RAMiK4/rlx-patches]RLX Patches[/URL][/b]`
- *Логотип в шапке* (header logo), with the header logos of the app only
- No long dash (—) in the post, in the notes and translations, or anywhere on GitHub: a hyphen (-) or a colon
- No "test version" note next to dev patches versions, users could misread it
- What's new is a plain list, without a line for the YouTube and patches versions (such as "YouTube 21.44.528, Morphe Patches 2.1.0 (стабильная версия)"). A stable version lists its full changelog, the best YouTube features first; a dev version lists the new features of all dev versions since the last release
- Link titles in `[color="#808080"]`, followed by the file size
- Section order: header, What's new, Features, Download, Mod info, Help (MicroG RE, playback fixes)

## Configuration

| File | Purpose |
|---|---|
| `addons/rlx/` | Changes of the mod to RLX Patches files (`git apply` patches, applied in name order; skipped once RLX Patches includes them, the build fails if one no longer applies). None at the moment |
| `extras/` | Additional patches: update check and experimental notice. Strings of `extras/strings/<locale>/` are appended to the YouTube ones (the build fails if RLX Patches already has one of them). The update checker also turns off the patches update check of the RLX about page |

The package is set in the `build_app` call of `.github/workflows/release.yml`. Settings, icons and theme defaults come from RLX Patches (`rlx/defaults.json` there).

## Downloads (Cloudflare R2)

Published builds are uploaded to the R2 bucket `R2_BUCKET` (the variable `DL_BASE_URL` is required to publish; the APKs are not attached to the GitHub release): the APKs to `apk/`, the update info to `updates/morphe.json`, and also to `updates/morphe-stable.json`, for now every published build, also on a dev Morphe version (the update channel *Stable versions only* of the app checks that file). The apps check `DL_BASE_URL/updates/morphe.json` and download the APK from `DL_BASE_URL/apk/`, so they no longer depend on GitHub. The APKs of the last 3 builds are kept. The clone of earlier releases gets no new builds: its update info (`hiby`) offers the new app, with a note that it is installed as a new app. `cloudflare/worker.js` is the Worker (`cdn`) that serves the bucket (binding `BUCKET`, read only). `updates/*.json` in this repository stays up to date for builds that still check GitHub.

With the optional D1 binding `STATS` (database `stats`), the Worker counts per day the APK downloads per file and the update checks per variant, which is about the number of installs in use; only the path, the day and a count are stored. The page `DL_BASE_URL/stats?key=<STATS_KEY>` shows the counts, once the secret `STATS_KEY` is set on the Worker (Settings → Variables and Secrets); without it the page does not exist. Ready-made queries for the D1 console: `cloudflare/stats.sql`.

The update address is built into each APK: `DL_BASE_URL` must not change, or the builds that use it stop getting updates.

## Secrets (Settings → Secrets and variables → Actions)

| Name | Type | Value |
|---|---|---|
| `KEYSTORE_B64` | secret | Keystore, base64 |
| `KEYSTORE_PASSWORD` | secret | Keystore password (empty: Morphe default) |
| `KEY_ALIAS` | secret | Key alias (empty: `Morphe`) |
| `KEY_PASSWORD` | secret | Key password (empty: `Morphe`) |
| `CERT_SHA256` | variable | SHA-256 fingerprint of the signing certificate |
| `R2_ACCOUNT_ID` | secret | Cloudflare account ID |
| `R2_ACCESS_KEY_ID` | secret | R2 API token: access key ID (Object Read & Write, bucket only) |
| `R2_SECRET_ACCESS_KEY` | secret | R2 API token: secret access key |
| `R2_BUCKET` | variable | R2 bucket name |
| `DL_BASE_URL` | variable | Address of the Worker, without a trailing slash |
