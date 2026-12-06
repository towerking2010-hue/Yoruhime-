# YoruHime release readiness

This checklist is intentionally conservative. A passing CI build is not equivalent to a publish-ready Android release.

## Current baseline

- Latest integrated prototype/native branch CI passed on 2026-12-06 (GitHub Actions run [47638224967](https://github.com/towerking2010-hue/Yoruhime-/actions/runs/47638224967), commit `75c3f377`).
- The run passed VRM converter regression, original Ayaka model fingerprint verification, GLB preparation, unit tests, Android Lint, APK alignment/signature checks and an Android 12 emulator cold launch.
- Emulator diagnostics confirmed Filament's Vulkan backend loaded the actual Ayaka GLB, found 3 skins / 657 joints / 28 animation clips, and rendered 126,440 visible framebuffer pixels. The captured emulator screenshot is attached to the workflow diagnostics artifact.
- The artifact is a debug APK, not a Play Store release. The merged integration commit and subsequent UI polish require a fresh build before the artifact is treated as current.
- A launch crash was previously reported on the physical Galaxy A31. Emulator success does not resolve that device-specific report.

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
| CI compile, unit tests, lint and debug APK packaging | Passed on integrated commit `75c3f377`; re-run after latest UI polish. |
| Android 12 emulator cold launch | Passed on integrated commit; Activity resumed in 3.2 seconds. |
| Android 12 emulator avatar render | Passed: Vulkan backend and visible framebuffer pixels confirmed; 28 clips loaded. |
| Galaxy A31 cold launch | Not verified; previous phone crash still requires retest. |
| Galaxy A31 visible avatar and sustained rendering | Not verified. |
| Galaxy A31 voice, camera, diary and notifications | Not verified. |
| Production signing and store distribution | Not ready; current artifact is debug-signed. |
