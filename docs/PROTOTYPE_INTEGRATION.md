# Rin-Chan + Amity AI prototype integration

## Decision

YoruHime remains the single product and Ayaka Tōjō remains its only companion identity. Rin-Chan and Amity AI are treated as feature prototypes, not as alternate characters or app shells to merge wholesale.

## What was inspected

### Rin-Chan

- Kotlin / Jetpack Compose Android companion prototype.
- Persistent Room-backed chat history and migration from preferences.
- Gemini-backed chat with a rule-based offline response path.
- Emotion tags that drive avatar expressions.
- User preferences for nickname, warmth and tsundere intensity.
- Speech input/output and a Live2D WebView stage.
- Camera preview and local memory notes.

### Amity AI

- Kotlin / Jetpack Compose companion prototype.
- Mood/dialogue catalogue and emotional reactions.
- Voice-chat UI and system TTS manager.
- Diary entries stored locally in Room.
- Focus/study sessions and study progress.
- Camera face tracking and image/media processing.
- Companion affinity, gifts, outfits and background customization.

## Features retained or integrated into YoruHime

| Prototype capability | YoruHime decision |
|---|---|
| Persistent conversation history | Keep YoruHime's local conversation store and bounded context. |
| Emotion-tagged replies | Keep YoruHime's semantic mood/gesture planner; do not copy another character's expression vocabulary blindly. |
| User-controlled memories | Keep explicit, reviewable and deletable memories. |
| Voice conversation | Keep YoruHime's push-to-talk recognition, Android TTS and optional user-installed Kokoro voice. |
| Daily mood check-in | Keep YoruHime's local mood check-in. |
| Focus/study timer | Keep YoruHime's existing focus and bond flow. |
| Private diary | Added to Reborn as an explicitly user-authored, local-only diary with mood tags and delete controls. It is never auto-generated from chats or sent to the AI. |

## Deliberately not copied

- Rin/Yuki character prompts, names, images, Live2D model files or UI branding. These would replace Ayaka rather than improve her.
- User-facing tsundere/warmth sliders as a second personality system. Ayaka's established identity and adaptive situational tone remain the source of truth; settings should stay focused and uncluttered.
- Face tracking and inferred stress/emotion analysis. These introduce privacy, false-positive and battery risks and are not needed for the companion experience.
- Gifts, outfits, affinity shops and character wallpaper systems. They add a second progression/customization model and conflict with the current Ayaka-first design.
- Video understanding. The current selected provider route is not guaranteed to support video input; the app must not advertise it as available.
- Prototype Live2D renderers. Native Filament and the creator-provided Ayaka VRM remain the active avatar path.

## Data and privacy rules

- Diary entries are written only by the user, remain in the local SQLite database, and can be deleted individually.
- Mood tags are user-selected, not inferred from the camera. When cloud chat is enabled, the current self-reported daily mood may be included as optional context; it is not treated as a diagnosis.
- No new cloud upload is introduced by the diary.
- No API key, model purchase, paid fallback or automatic top-up is added.
- Existing user data must not be destroyed by schema upgrades. The diary table is introduced through a versioned SQLite migration.

## Remaining engineering work

- Verify the SQLite v2-to-v3 diary migration on an Android 12 device and confirm old chat/mood rows remain intact.
- Reconcile the Reborn application ID with the previous YoruHime package so upgrades and existing local data can be preserved.
- Investigate the previously documented target-phone launch crash and verify native Filament visibility on the Galaxy A31.
- Confirm the Ayaka model distribution terms with its creator before any public or monetized release.
- Configure a private release-signing key; CI debug signing is not a production release process.
