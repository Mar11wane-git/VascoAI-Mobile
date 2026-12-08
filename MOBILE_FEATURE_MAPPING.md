# VascoAI Mobile — Feature mapping

How each web feature reaches the app, under the architecture in
[MOBILE_ARCHITECTURE.md](MOBILE_ARCHITECTURE.md): Capacitor loads the production site, and a guarded
native layer lives in the web code.

**Legend**
- **As is:** works in the WebView with no change. It is still tested on devices.
- **Bridge:** the web code calls `native.js` when it runs in the app.
- **Backend:** needs the additive backend change described in the architecture.

## Account and session

| Feature | Web implementation | App | Work |
|---|---|---|---|
| Register / login (email) | `AuthPage.jsx` → `/api/auth/register`, `/login`, HttpOnly cookie | As is | Verify the cookie survives an app kill and a reboot (Android cookie flush) |
| Session restore | `App.jsx` → `/api/auth/me` on start | As is | Also run it on app resume |
| Logout | `/api/auth/logout` | As is | — |
| Google sign-in | popup + `postMessage` + `/api/auth/oauth/status` | **Backend + Bridge** | System browser → `vascoai://oauth` → `/api/auth/oauth/redeem` |
| GitHub sign-in (device flow) | `/api/auth/github/device/start` + `/poll` | Bridge | Open `verification_uri` with `openExternal`; copy the code with the clipboard |
| GitHub sign-in (redirect mode) | `/api/auth/github/login` popup | **Backend + Bridge** | Same hand-off as Google |
| Sign in with Apple | — (does not exist) | **Open question** | See the roadmap's open questions |
| Profile, avatar upload | `ProfilePage.jsx`, `/api/profile*` | As is | The avatar file input opens the native picker (camera or gallery); check on both platforms |
| Active sessions, revoke | `/api/profile/sessions` | As is | — |
| Delete account | `/api/profile/delete` | As is | Required by Apple; also linked from the store listing |
| Usage | `/api/profile/usage` | As is | — |
| Admin stats and errors | `/api/admin/*` | As is | — |

## Chat and agent

| Feature | Web implementation | App | Work |
|---|---|---|---|
| Streaming answers | `streamAgent` (SSE over `fetch`) → `/api/agent/stream` | As is | Check the composer stays above the keyboard while streaming |
| Stop / cancel | `AbortController` + `/api/agent/runs/{id}/cancel` | As is | Haptic feedback on stop |
| Regenerate / retry / retry with free model | `AgentMessage.jsx` | As is | — |
| Markdown, code highlighting | `marked` + DOMPurify + highlight.js | As is | — |
| Copy message or code | `navigator.clipboard` | As is | Verify on iOS. If it fails, the fallback is the Clipboard plugin |
| Tool activity, sources | `AgentMessage.jsx` | As is | Source links → `openExternal` (one delegated listener) |
| Conversation history, rename, delete, sync | `convSync.js`, `/api/conversations` | As is | — |
| Export conversation (.md) | `<a download>` blob (`App.jsx` `handleExportChat`) | **Bridge** | `deliverFile` → share sheet |
| Provider / model choice, API keys | `/api/models`, `/api/settings/keys` | As is | "Obtenir une clé ↗" → `openExternal` |
| System prompt, settings | `localStorage` + `/api/profile` | As is | — |
| Paste an image into the composer | `clipboardData` | As is | — |

## Files and media

| Feature | Web implementation | App | Work |
|---|---|---|---|
| File and image upload | `<input type=file>` → `/api/upload` (`uploads.js`) | As is | Check the Android chooser offers camera, gallery and files, and that the iOS sheet does too; respect `/api/upload/config` limits |
| Image generation and display | `/api/image` signed URLs | As is | — |
| Image lightbox, save image | lightbox in `App.jsx` | **Bridge** | Add "Partager / Enregistrer" in the app through `deliverFile` |
| Video reels, playback | `ReelPlayer.jsx` (canvas + audio) | As is | Check audio plays after a tap on iOS |
| Reel MP4 export | WebCodecs + `mp4-muxer`, MediaRecorder fallback, `deliverFile` | **Bridge** | Route `deliverFile` to the native share sheet. On iOS, check which path runs (WebCodecs or the fallback) |
| Reel cloud save | `/api/videos*` | As is | — |

## Voice

| Feature | Web implementation | App | Work |
|---|---|---|---|
| Voice Live (Gemini Live, direct token) | `VoiceModeOverlay.jsx`, worklets, `voice-live-worker.js` | As is | Declare the microphone permission in Android and iOS. Check the mic prompt, the latency, barge-in, and the earpiece versus speaker route |
| Voice fallback pipeline (STT → reply → TTS) | `/api/voice/transcribe`, `/reply`, `/api/tts` | As is | — |
| TTS on a message, auto-TTS | `/api/tts` → `<audio>` | As is | Check playback works without a fresh tap on iOS (`allowsInlineMediaPlayback`) |
| Stop voice when leaving the app | — | **Bridge** | On `appStateChange` to the background: close the mic and the session |

## App-only additions

| Addition | How |
|---|---|
| Icon, splash, app name "Vasco AI" | Generated from the Vasco logo (`VascoLogo.jsx` / `favicon.svg`) on the dark `#06060b` background |
| Safe areas, notch, home bar | `viewport-fit=cover` set at runtime, plus CSS under `html.is-native` |
| Status bar follows the dark or light theme | StatusBar plugin, from the theme effect in `App.jsx` |
| Keyboard never hides the composer | Keyboard plugin resize mode, plus CSS |
| Android back button | `native.js` handler (see architecture §6) |
| Haptics | Send, stop, voice open and close |
| External links in the system browser | Delegated listener → Browser plugin |
| Offline screen | Bundled `www/` page with "Réessayer" |
| Biometric app lock (optional, off by default) | Biometric plugin + a setting stored on the device |
| Push notifications | **Not in the first release** (architecture §2) |
