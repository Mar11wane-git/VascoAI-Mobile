# VascoAI Mobile — Feature mapping

How each web feature behaves in the **installed PWA**, under
[MOBILE_ARCHITECTURE.md](MOBILE_ARCHITECTURE.md) (revision 3.3).

- Every row is tested on the **iPhone 13** and on **Android**, installed and in the normal mobile
  browser.
- Tests run on production with the tester flag on (architecture §5).
- Nothing is assumed to work until it has run on a device. Results go in `DEVICE_TESTS.md`.

**Legend**
- **As is:** no code change expected. Device test only.
- **PWA:** handled by `pwa.js` or `pwa.css`, active only when the flag is on.
- **Backend:** needs the additive backend change.
- **Risk:** a failure on iOS is plausible.

## Account and session

| Feature | Web implementation | Installed app | Work / what to check |
|---|---|---|---|
| Register / login (email) | `AuthPage.jsx` → `/api/auth/register`, `/login`, HttpOnly cookie | As is | The session survives closing the app and rebooting |
| Session restore, logout | `/api/auth/me`, `/api/auth/logout` | As is | Logout also deletes `vasco_oauth_pending` |
| Google sign-in | popup + `postMessage` + `/api/auth/oauth/status` | **Risk** → maybe **PWA + Backend** | Test as is in Phase 2. If the app stays signed out → hand-off (architecture §6.3–6.4) |
| GitHub sign-in (device flow) | `/device/start` + `/device/poll` | As is (+ poll on `visibilitychange`) | The code is shown and copied. `verification_uri` opens (record where: Custom Tab, Safari view, or Safari). The user returns (✕, « OK », or the app switcher) and the app signs in |
| GitHub sign-in (redirect mode) | `/api/auth/github/login` popup | Same as Google | Same as Google |
| Profile, avatar upload | `ProfilePage.jsx`, `/api/profile*` | As is | The picker offers camera, photos, and files |
| Sessions, delete account, usage | `/api/profile/*` | As is | — |

## Chat and agent

| Feature | Web implementation | Installed app | Work / what to check |
|---|---|---|---|
| Streaming answers (SSE) | `streamAgent` → `/api/agent/stream` | As is | The worker never touches `/api/`. The stream holds during long tool calls |
| Stop, regenerate, retry | `AgentMessage.jsx`, `/api/agent/runs/{id}/cancel` | As is | Vibration on stop (Android) |
| Markdown, code, copy | `marked`, DOMPurify, highlight.js, `navigator.clipboard` | As is | Copy works on iOS when installed |
| Tool activity, sources | `AgentMessage.jsx` | As is | Source links open outside the app (record how). Coming back keeps the conversation |
| History, rename, delete, sync | `convSync.js`, `/api/conversations` | As is | iOS installed mode has its own `localStorage`. Server sync fills it after sign-in |
| Export conversation (.md) | `<a download>` blob | **PWA** | `deliverFile`: `canShare` → share sheet. Else download. Installed iOS without share → new view + clipboard |
| Provider / model, API keys, system prompt | `/api/models`, `/api/settings/keys` | As is | — |
| Paste an image | `clipboardData` | As is | — |
| Composer and keyboard | CSS | **PWA** | Composer above the keyboard. Nothing under the home bar or status bar |

## Files and media

| Feature | Web implementation | Installed app | Work / what to check |
|---|---|---|---|
| File and image upload | `<input type=file>` → `/api/upload` | As is | Camera, photos, and files on both platforms. `/api/upload/config` limits respected |
| Image generation and display | `/api/image` signed URLs | As is | Never cached by the worker |
| Image lightbox: share / save | lightbox in `App.jsx` | **PWA** | New button → `deliverFile` (same fallbacks, the last one opens the image for a long-press save) |
| Reels playback | `ReelPlayer.jsx` | As is · **Risk** (iOS audio) | Sound plays after the first tap |
| Reel MP4 export | WebCodecs + `mp4-muxer`, MediaRecorder fallback, `deliverFile` | As is · **Risk** (iOS) | Record which encoder path iOS takes. `deliverFile` checks `canShare` before sharing; the file reaches Photos or Files |
| Reel cloud save | `/api/videos*` | As is | — |

## Voice

| Feature | Web implementation | Installed app | Work / what to check |
|---|---|---|---|
| Voice Live (Gemini Live direct token) | `VoiceModeOverlay.jsx`, worklets, worker | As is · **Risk** (iOS mic when installed) | Mic prompt, latency, barge-in, speaker route. Does iOS ask for the mic again on each launch? |
| Voice fallback pipeline | `/api/voice/transcribe`, `/reply`, `/api/tts` | As is | — |
| TTS, auto-TTS | `/api/tts` → `<audio>` | As is · **Risk** (iOS autoplay) | Plays without a fresh tap where the web does |
| Leaving the app, or losing the network, during voice | — | **PWA** | On `visibilitychange` to hidden or `offline`: close the mic and the session, with a message |

## Offline and errors

| Situation | Handled by | What to check |
|---|---|---|
| Opening the app with no network | Worker → `/static/offline.html` | The offline screen with « Réessayer », never a stale page |
| Network lost with the app open | `api.js` (`ApiError` `offline` / `network`, 60 s stall detector) + the « Hors ligne » banner from `pwa.js` | The banner appears and goes away. Sending shows the existing French error. Nothing is stuck spinning |
| Network back | `online` event | The banner goes away. Retry works |

## App-only

| Addition | How |
|---|---|
| Install on Android | Manifest + worker + `beforeinstallprompt` → « Installer l'application » (settings + one-time hint, `is-mobile`, testers only until Phase 6) |
| Install on iPhone | One-time hint with Partager → « Sur l'écran d'accueil » (`is-mobile` on iOS Safari, testers only until Phase 6) |
| Icon, name, splash, theme colour | Manifest (`/manifest.webmanifest`, icons under `/static/icons/`), `apple-touch-icon`, iOS startup images, `#06060b` |
| Safe areas and status bar | `viewport-fit=cover` at runtime in `is-pwa` + `pwa.css` |
| Android back button | History entries for overlays (architecture §8) |
| Updates | New deploy → new worker → takes over at the next launch. Never a stale page |
| Push notifications | **Later** (architecture §9) |

## Desktop must stay unchanged (with the flag on, as a tester)

| Device | Expected | How it is checked |
|---|---|---|
| Windows PC with a mouse | No `is-*` class, no service worker, no install hint. Same screenshots as before | Owner's PC, Chrome and Edge |
| **Touch-screen desktop**: Windows touch laptop, Surface, all-in-one | Same as above, **even when touching the screen** | A real touch-screen PC if one is available. Otherwise Chrome DevTools on the owner's PC: Sensors → Touch « Force enabled », with the **desktop** user agent kept (no device preset). DevTools → Application must show no service worker and no `is-*` class on `<html>` |
| Desktop browser with the site installed (Chrome/Edge « Installer ») | Opens in its own window as the normal website: no `is-pwa`, no service worker | Owner's PC, after Phase 7 only. During testing, the manifest is only served to testers |
