# YoruHime release readiness

This checklist is intentionally conservative. A passing CI build is not equivalent to a publish-ready Android release.

## Current baseline

- Native Filament Reborn branch has a successful GitHub Actions build recorded on 2026-11-25.
- That run assembled a debug APK, ran lint, verified APK alignment/signature and ran an Android 12 emulator smoke workflow.
- The artifact was a debug build, not a Play Store release.
- The repository README also records a launch crash reported on the target phone. That issue must be investigated and re-tested rather than treated as resolved by emulator CI.

## Release blockers

- [ ] Reproduce and fix the reported launch crash on the Samsung Galaxy A31 (Android 12).
- [ ] Confirm Ayaka renders visibly, correctly framed and without Vulkan/GPU crashes on the physical device.
- [ ] Verify chat, offline fallback, free-provider failure handling, voice, microphone permission denial, camera capture confirmation, memory controls, diary, focus timer and bedtime notifications on-device.
- [ ] Verify the Reborn SQLite v2-to-v3 migration retains Reborn chat, mood and memory rows.
- [ ] Decide whether legacy Room data needs an explicit export/import path. Reborn currently uses com.yoruhime.reborn, while the previous YoruHime app used com.aistudio.yoruhime.dpxmzt; these are separate Android packages. The old app's private database is not automatically visible to Reborn, and the two installations cannot update one another in place.
- [ ] Configure a user-owned production signing key through protected CI secrets. Never publish an APK signed with a disposable CI debug key.
- [ ] Obtain written permission from the Ayaka VRM creator for the intended distribution model. The repository's attribution note describes author-only, personal/non-profit use and does not grant commercial redistribution rights.
- [ ] Validate the optional Kokoro model's cold start, memory, thermal load, synthesis latency and fallback on the Galaxy A31. Keep it opt-in and removable.
- [ ] Complete accessibility, small-screen layout, keyboard resizing, process-death recovery, battery and privacy checks.
- [ ] Prepare store listing, privacy policy, data-safety declarations, content rating, screenshots and signed release bundle/APK.

## Device test record

Do not mark any item as device-verified until the user confirms the result on the Galaxy A31 or a test report is captured from that physical device.

| Test | Status |
|---|---|
| CI compile, unit tests, lint and debug APK packaging | Previously passed on the native branch; re-run after integration changes. |
| Android 12 emulator smoke | Previously run by CI; re-run after integration changes. |
| Galaxy A31 cold launch | Not verified; launch crash is documented. |
| Galaxy A31 visible avatar and sustained rendering | Not verified. |
| Galaxy A31 voice, camera, diary and notifications | Not verified. |
| Production signing and store distribution | Not ready. |
