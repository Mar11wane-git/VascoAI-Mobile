# VascoAI Mobile — Feature mapping

How each web feature behaves in the **installed PWA**, under
[MOBILE_ARCHITECTURE.md](MOBILE_ARCHITECTURE.md). Every row is tested on the iPhone 13 and on Android,
both installed and in the normal mobile browser. Nothing is assumed to work until it has run on a
device.

**Legend**
- **As is:** no code change expected. Device test only.
- **PWA:** handled by `pwa.js` or `pwa.css` in installed mode.
- **Backend:** needs the additive backend change.
- **Risk:** where a failure on iOS is plausible.

## Account and session

| Feature | Web implementation | Installed app | Work / what to check |
|---|---|---|---|
| Register / login (email) | `AuthPage.jsx` → `/api/auth/register`, `/login`, HttpOnly cookie | As is | The session survives closing the app and rebooting the phone |
| Session restore | `/api/auth/me` on start | As is | — |
| Logout | `/api/auth/logout` | As is | — |
| Google sign-in | popup + `postMessage` + `/api/auth/oauth/status` | **Risk** → maybe **PWA + Backend** | Test as is first. If the app stays signed out, build the hand-off (architecture §6) |
| GitHub sign-in (device flow) | `/device/start` + `/device/poll` | As is | The verification page opens, the code copies, and the app signs in |
| GitHub sign-in (redirect mode) | `/api/auth/github/login` popup | Same as Google | Same as Google |
| Profile, avatar upload | `ProfilePage.jsx`, `/api/profile*` | As is | The picker offers camera, photos, and files |
| Active sessions, revoke, delete account, usage | `/api/profile/*` | As is | — |

## Chat and agent

| Feature | Web implementation | Installed app | Work / what to check |
|---|---|---|---|
| Streaming answers (SSE) | `streamAgent` → `/api/agent/stream` | As is | The worker never touches it. The stream holds during long tool calls |
| Stop / cancel, regenerate, retry | `AgentMessage.jsx`, `/api/agent/runs/{id}/cancel` | As is | Vibration on stop (Android) |
| Markdown, code, copy | `marked`, DOMPurify, highlight.js, `navigator.clipboard` | As is | Copy works on iOS when installed |
| Tool activity, sources | `AgentMessage.jsx` | As is | Source links open in the in-app browser sheet and the app comes back cleanly |
| History, rename, delete, sync | `convSync.js`, `/api/conversations` | As is | iOS installed mode has its own `localStorage`. Sync from the server fills it after sign-in |
| Export conversation (.md) | `<a download>` blob | **PWA** | Share sheet with the `.md` file, falling back to the current download |
| Provider / model, API keys, system prompt | `/api/models`, `/api/settings/keys` | As is | — |
| Paste an image | `clipboardData` | As is | — |
| Composer and keyboard | CSS | **PWA** | Composer stays above the keyboard. Nothing is hidden behind the home bar |

## Files and media

| Feature | Web implementation | Installed app | Work / what to check |
|---|---|---|---|
| File and image upload | `<input type=file>` → `/api/upload` | As is | Camera, photos, and files on both platforms. `/api/upload/config` limits respected |
| Image generation and display | `/api/image` signed URLs | As is | Not cached by the worker |
| Image lightbox: share / save | lightbox in `App.jsx` | **PWA** | Add « Partager / Enregistrer » via `navigator.share({files})` |
| Reels playback | `ReelPlayer.jsx` | As is · **Risk** (iOS audio) | Sound plays after the first tap |
| Reel MP4 export | WebCodecs + `mp4-muxer`, MediaRecorder fallback, `deliverFile` → share on touch | As is · **Risk** (iOS) | Record which path iOS takes. The file reaches Photos or Files through the share sheet |
| Reel cloud save | `/api/videos*` | As is | — |

## Voice

| Feature | Web implementation | Installed app | Work / what to check |
|---|---|---|---|
| Voice Live (Gemini Live direct token) | `VoiceModeOverlay.jsx`, worklets, worker | As is · **Risk** (iOS mic in installed mode) | The mic prompt appears, latency and barge-in work, the speaker route is right. Check whether iOS asks for the mic again on each launch |
| Voice fallback pipeline | `/api/voice/transcribe`, `/reply`, `/api/tts` | As is | — |
| TTS on a message, auto-TTS | `/api/tts` → `<audio>` | As is · **Risk** (iOS autoplay) | Plays without a fresh tap where the web does |
| Leaving the app during voice | — | **PWA** | On `visibilitychange` to hidden: close the mic and the session |

## App-only

| Addition | How |
|---|---|
| Install on Android | Manifest + worker + `beforeinstallprompt` → « Installer l'application » (settings + one-time hint, `is-mobile` only) |
| Install on iPhone | One-time hint with the Partager → « Sur l'écran d'accueil » steps (`is-mobile` on iOS Safari only) |
| Icon, name, splash, theme colour | Manifest, `apple-touch-icon`, iOS startup images, `#06060b` |
| Safe areas and status bar | `viewport-fit=cover` at runtime + `pwa.css` |
| Android back button | History entries for overlays (architecture §8) |
| Offline screen | `offline.html` served by the worker when a navigation fails |
| Updates | New deploy → new worker → takes over at the next launch. Never a stale page |
| Push notifications | **Later** (architecture §9) |
