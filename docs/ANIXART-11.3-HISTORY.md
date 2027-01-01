# Anixart patches — project history and maintenance notes

> Internal handoff document. Keep this file updated when Anixart compatibility, patch logic, build/release flow, or Morphe source behaviour changes.

## Project

- Repository: https://github.com/Error404rt/Anixart-patches
- Maintainer: Error404rt
- Platform: Morphe Patches
- Target app: Anixart
- Android package: `com.swiftsoft.anixartd`
- Current supported Anixart version: **11.3**
- Patch: **Remove ads**
- License: GPLv3

## Branches and release model

- `dev` is the working/integration branch. Implement and validate changes here first.
- `main` is the stable branch. Promote tested changes from `dev` only after device verification.
- Do not force-push or overwrite unrelated changes on `main`. If a direct dev → main PR conflicts, create a release branch from the current `main`, bring over only the intended changes, and merge through a PR.
- Dev builds are test artifacts. They are not automatically published as Morphe releases.
- Stable publication is handled by `.github/workflows/release.yml` and `semantic-release`. The release workflow runs on pushes to `main` (and can be manually dispatched).
- Conventional commit types drive versioning: `fix` / `bump` / `perf` → patch; `feat` → minor. Check `.releaserc` before changing release conventions.
- Do not manually edit `patches-list.json` or `patches-bundle.json`; they are generated during the semantic-release workflow.

## Anixart 11.3 investigation

The Anixart 11.3 APK was reverse-engineered to identify the current ad pathways and stable patch fingerprints. The APK analysis was performed during the development session; local analysis artifacts were stored outside the repository at the time:

- `/mnt/data/anixart-analysis`
- `/mnt/data/anixart-apk-analysis.zip`

Those local paths are session artifacts, not repository files. Re-run the analysis if they are no longer available.

### Ad pathways handled by Remove ads

1. **Banner advertising** — the app's own suppressed-ads predicate is patched to return `true`, preventing normal banner loading and collapsing the banner container.
2. **Fallback banner placeholder** — `DisplayCompat.IIIIllIII1(Activity)` can recreate a 50dp fallback strip containing the centered `Реклама` label when the regular banner view is unavailable. This must also be disabled; otherwise the banner itself disappears but an empty labelled rectangle remains.
3. **Kodik pre-roll** — `KodikAdActivity.onCreate(Bundle)` is intercepted so the ad activity calls `advertEnded()` and returns before the ad WebView is initialized.
4. **Kodik information dialog** — the one-time disclaimer in `EpisodesFragment.onShowKodikAd` is bypassed where its fingerprint and expected instructions are found. This part is intentionally best-effort/non-fatal.
5. **Interstitial ads** — the interstitial load and show methods in `EpisodesFragment` are short-circuited.

### Relevant source files

- `patches/src/main/kotlin/app/error404rt/patches/anixart/AnixartAdsPatch.kt`
  - Defines the Remove ads patch and its three user-facing options.
  - The source intentionally avoids dollar-sign characters because a previous Kotlin string-template mistake caused literal template text to reach smali compilation. Keep smali assembly as explicit string concatenation unless there is a safe reason to change it.
- `patches/src/main/kotlin/app/error404rt/patches/anixart/Fingerprints.kt`
  - Contains the Anixart 11.3 fingerprints, including `AdsSuppressedFingerprint`, `BannerPlaceholderFingerprint`, Kodik fingerprints, and interstitial fingerprints.
- `patches/src/main/kotlin/app/error404rt/patches/shared/Constants.kt`
  - Declares package name, APK type, icon colour and supported target version 11.3.

### Important implementation detail: empty “Реклама” strip

The first working ad-removal implementation hid the banner but left a blank rectangle with the text **«Реклама»** at the bottom of the home screen.

Root cause:
- `DisplayCompat.IIIIllIII1(Activity)` created the fallback/placeholder strip.
- Removing the normal banner did not prevent this fallback UI from being reconstructed.

Fix:
- Added `BannerPlaceholderFingerprint` to `Fingerprints.kt`.
- When `removeBannerAds` is enabled, inject `return-void` at the start of that method:
  `BannerPlaceholderFingerprint.method.addInstructions(0, "return-void")`.
- This prevents the placeholder strip and its label from being created.

The user installed and tested the resulting MPP on-device and confirmed that the ad-removal behaviour, including removal of the empty placeholder, worked correctly.

## User-facing patch options

All three options default to `true`:

| Key | UI title | Behaviour |
| --- | --- | --- |
| `removeBannerAds` | Баннерная реклама | Removes the bottom banner and the «Реклама» placeholder |
| `removeInterstitialAds` | Межстраничная реклама | Blocks interstitial ad loading/showing |
| `removeKodikPreRoll` | Реклама перед Kodik | Skips the Kodik pre-roll and its one-time information dialog |

Compatibility metadata:
- Package: `com.swiftsoft.anixartd`
- App name: `Anixart`
- File type: APK
- Target: `11.3`

## Verified development build

The dedicated workflow is `.github/workflows/build-dev-mpp.yml`.

- Workflow: **Build Dev MPP**
- Run ID: `53174505096`
- Run number: **13**
- Artifact: `Anixart-11.3-Dev-13.mpp`
- Artifact size reported at the time: **703,668 bytes**
- SHA-256: `151a5ffcd8f7f1bc93ac745f21570e0a8bf15fb36d526329bbd8b2edb7eb4de0`
- Workflow: https://github.com/Error404rt/Anixart-patches/actions/runs/53174505096

This was a development/test artifact. Do not confuse its checksum with the separately built stable release asset.

## Promotion to main

The first attempt to open a direct `dev → main` PR encountered conflicts because `main` contained independent README cleanup commits.

Safe promotion procedure used:
1. Created `release/anixart-11.3` from the then-current `main`.
2. Brought over the intended Anixart 11.3 patch, fingerprint, compatibility, README and workflow changes.
3. Kept the APK used for reverse-engineering out of the stable branch.
4. Opened PR #7: https://github.com/Error404rt/Anixart-patches/pull/7
5. Verified that it was mergeable and had no commits behind the base.
6. Merged PR #7 normally (no force-push).
7. Closed the earlier conflicting PR #6 without merging it.

Merge commit:
- `2b4d0ef6e9e521fa46bd10815aef4765ae2b8487`

Post-merge checks confirmed that both README files contained the 11.3 compatibility information and that `BannerPlaceholderFingerprint` was present on `main`.

## Stable Morphe release

The stable release was subsequently published by the repository's existing semantic-release workflow.

- Version/tag: **v2.0.1**
- Release: https://github.com/Error404rt/Anixart-patches/releases/tag/v2.0.1
- Asset: `patches-2.0.1.mpp`
- Asset URL: https://github.com/Error404rt/Anixart-patches/releases/download/v2.0.1/patches-2.0.1.mpp
- Published: 2027-01-01
- Release notes: fix for the Anixart 11.3 banner placeholder.
- The release asset was reported as 703,663 bytes; GitHub reported SHA-256 digest `57794754ee1fc0fa1347efc9f1b01ea21114290778b8d1c0ebf2879e416756da`.

The release process generated/updated:
- `patches-bundle.json` — current bundle version and stable MPP download URL.
- `patches-list.json` — patch metadata, options and Anixart 11.3 compatibility.
- GitHub Release and its MPP asset.

Important distinction:
- The dev workflow's MPP artifact is for manual testing.
- The stable Morphe source consumes the published release metadata and stable release asset. A merge to `main` alone is not the same thing as publishing a stable bundle.

### Morphe source troubleshooting

If the repository and stable release are correct but the source appears stale or the patch list is empty:

1. Check the GitHub Release page and confirm that the MPP asset exists.
2. Check `patches-bundle.json` for the current version and release download URL.
3. Check `patches-list.json` for the expected patch and target version.
4. In Morphe Manager, refresh/update the existing source and reopen its patch list.
5. Do not add the same repository again if it is already present.

The repository was already registered in Morphe Archive during this troubleshooting. The v2.0.1 release and its metadata were verified on GitHub, and the user subsequently confirmed that everything worked in Morphe. There was no need to create a duplicate source.

A missing Android push notification is not, by itself, proof that a source release failed. Distinguish a notification issue from source refresh/indexing and patch-list visibility.

## README and documentation

Both `README.md` and `README.en.md` were updated for Anixart 11.3. The previous v2.0.0 release is documented as the release for Anixart 10.5. The stable README points to the Morphe add-source URL and explains installation.

## Build and maintenance checklist

Before changing the patch:
- Confirm the exact Anixart APK version and package name.
- Re-check fingerprints against that APK; obfuscated method names may change between app versions.
- Keep optional/best-effort hooks non-fatal where appropriate, but do not silently ignore failure of a required fingerprint.
- Build the MPP and inspect the build output.
- Test the patched app on-device, including home-screen banner area, interstitial transitions, and Kodik playback.
- Verify that each option can be disabled independently and that defaults remain intentional.

Before promoting:
- Commit to `dev` first.
- Run **Build Dev MPP** and test the artifact.
- Promote only after the user confirms the result.
- Preserve unrelated `main` history; use a release branch and PR if needed.
- Verify the resulting files and commit on `main`.

Before/after stable release:
- Use conventional commit messages so semantic-release calculates the intended version.
- Let `release.yml` generate release metadata; do not hand-edit generated JSON.
- Verify the GitHub Release, MPP asset, `patches-bundle.json`, and `patches-list.json`.
- Refresh the existing Morphe source and confirm the patch appears.

## Current status at the time this document was written

- Anixart 11.3 compatibility: implemented.
- Remove ads patch: implemented and device-tested by the user.
- Bottom «Реклама» placeholder: fixed and device-tested.
- Changes merged into `main`: yes, via PR #7.
- Stable release: v2.0.1 published with MPP asset.
- Morphe: user confirmed that the source/patch list worked after the release troubleshooting.
- Next work: no pending change is implied. Re-check the target APK before starting a new compatibility update.
