# VascoAI Mobile — Architecture (design)

Status: **draft, waiting for approval** · Date: 2026-12-08
Companion docs: [MOBILE_FEATURE_MAPPING.md](MOBILE_FEATURE_MAPPING.md) · [MOBILE_IMPLEMENTATION_ROADMAP.md](MOBILE_IMPLEMENTATION_ROADMAP.md)

## 1. Intent

Ship VascoAI as an **Android and iOS app** while the web app (https://vasco-omega.vercel.app, repo
`Mar11wane-git/VascoAI`) stays exactly as it is.

What the owner asked for, in their words:
- The app must be **beautiful** and feel premium on a phone.
- It must **not differ much from the web**: same product, same look, same features.
- **No release until everything works.** There is one first release, and it has every web feature.
- The mobile app lives in **its own repo**, `Mar11wane-git/VascoAI-Mobile` (this repo).

## 2. Goals, non-goals, anti-goals

**Goals**
- Every feature of the web app works in the app: email and OAuth sign-in, streaming chat, the agent and
  its tools, conversation history and sync, uploads, image generation, video reels with MP4 export,
  voice (Live and the fallback pipeline), TTS, settings, profile, usage, and API keys.
- Native touches that make it feel like an app: icon and splash, status bar that follows the theme,
  safe areas, keyboard handling, the Android back button, haptics, native share and save,
  external links in the system browser, an offline screen, and an optional biometric app lock.
- One codebase for the UI. A fix or feature shipped to the web reaches the app without a new store
  release.

**Non-goals (first release)**
- **Push notifications.** The backend has nothing to notify about yet. An agent run stops when its
  stream disconnects, and on Vercel a run cannot continue after the response ends. Push would need a
  background-job system first. That is a separate project.
- Answers that keep generating after the user leaves the app. This is the same limit as the web today.
- An offline mode for conversations beyond what the web already caches in `localStorage`.
- Any redesign of the web UI.

**Anti-goals (a failure even if it "works")**
- Any visible change or regression in the web app for web users.
- Weaker security: no session token in a URL, no API key in the app, and no CSRF or origin check
  relaxed.
- A second copy of the UI that drifts away from the web.
- An app that looks like "a website in a frame": wrong insets, the keyboard covering the composer,
  the back button quitting the app, or links opening inside the app.

## 3. Constraints found in the code

| Fact (where) | Consequence |
|---|---|
| Session is an HttpOnly cookie, `SameSite=Lax`. Login and register never return the token (`backend/main.py` `_browser_session`). | The WebView must be **same-origin with the backend** to keep this as is. Otherwise login must change. |
| The API also accepts `Authorization: Bearer` (`session_token`). | Available if ever needed. Not used by this design. |
| Google OAuth uses a popup, `postMessage` and a state cookie, then polls `/api/auth/oauth/status` (`AuthPage.jsx`, `main.py` 560-680). | Google blocks sign-in inside WebViews (`disallowed_useragent`). The app must use the **system browser plus a deep link**, which needs a backend addition. |
| GitHub sign-in uses the device flow, unless GitHub client secrets are set, in which case it uses a web redirect. | The device flow works in the app if the verification page opens in the system browser. The redirect mode needs the same handling as Google. |
| Voice Live uses AudioWorklets, a Web Worker, PCM, and a WebSocket direct to Google with a single-use token (`VoiceModeOverlay.jsx`, `backend/live.py`). | All of these exist in Android WebView and in iOS WKWebView (iOS 14.5+). Keeping the web code is far cheaper than rewriting the audio natively. |
| Reels are rendered on a canvas and exported with WebCodecs and `mp4-muxer`, with a MediaRecorder fallback (`ReelPlayer.jsx`, `reelExport.js`). | They only exist in a browser engine, which is another reason to keep the web UI. |
| Files are saved with `<a download>` and blob URLs (chat export, reel MP4). `navigator.share` is used for files on touch screens. | WebViews ignore `download`, and Android WebView has no Web Share. These go through native **Share / Filesystem**. |
| Links use `target="_blank"` (sources, profile links, "Obtenir une clé"). | In the app they must open in the system browser. |
| `index.html` has no `viewport-fit=cover`. The CSS already uses `env(safe-area-inset-*)` in 3 places. | The app turns `viewport-fit=cover` on at runtime. The web `index.html` is not touched. |
| Production runs on Vercel serverless (`vercel.json`, `maxDuration` 300). | No background work after a response ends. See the non-goals. |
| The owner works on Windows and has no Mac. | iOS builds run in the cloud: a GitHub Actions macOS runner, or Codemagic. |

## 4. Approaches considered

1. **React Native + Expo** (the owner's first proposal). Every screen is rewritten natively. Matching
   the web look means rebuilding the design system. Voice Live needs a native PCM streaming library,
   and reels need a WebView anyway. This means weeks more work, two UIs that drift apart, and the
   highest risk on the two hardest features.
2. **Capacitor with the web build bundled in the app.** The UI is shared, but the app's origin becomes
   `capacitor://localhost`. Every `fetch('/api…')`, image URL, worker URL and WebSocket URL must take a
   base URL. Login must switch to bearer tokens because iOS blocks third-party cookies, and CORS must
   open. This is a large change to web code and to authentication.
3. **Capacitor loading the production site** (`server.url`). **← chosen.** The WebView is same-origin
   with the backend, so cookies, CSRF checks, SSE, WebSockets, workers, and `/api/image` links all keep
   working unchanged. Web changes are additive and run only inside the app.

The owner approved Capacitor over React Native ("sf mezyan"). Choosing approach 3 over approach 2 is
the designer's call.

**Accepted trade-offs of approach 3**
- The Capacitor docs describe `server.url` mainly for live reload. It is supported, but it is not the
  default production setup. Mitigation: an offline page is bundled. If the store rejects the app or the
  approach misbehaves, approach 2 remains the fallback.
- Apple guideline 4.2 can reject "a website in a frame". Mitigation: the native features in §6 add real
  value (share and save, haptics, biometric lock, offline screen, native sign-in).
- The app needs the network to open. Vasco cannot work offline anyway.
- Any XSS in the web app could reach the native bridge. Mitigation: expose only low-risk plugins
  (§8). DOMPurify already guards the rendered markdown.

## 5. Structure

```
VascoAI (existing repo)                      VascoAI-Mobile (this repo)
├─ backend/   + app OAuth hand-off (§7)      ├─ capacitor.config.ts   server.url → production
└─ react-app/                                ├─ package.json          @capacitor/cli, core, android, ios + plugins
   └─ src/lib/native.js  (new, §6)           ├─ www/                  bundled offline page only
      + small, guarded hooks in              ├─ android/  ios/        native projects (committed)
        AuthPage, App, ReelPlayer, CSS       ├─ resources/            icon + splash sources
                                             ├─ .github/workflows/    Android + iOS cloud builds
                                             └─ MOBILE_*.md
```

The two repos meet at the web URL only. The app ships no copy of the web code. The web code holds a
small native layer (`native.js`) that does nothing outside the app.

## 6. The native layer in the web app (`react-app/src/lib/native.js`)

- `isNative()` returns `window.Capacitor?.isNativePlatform?.() === true`. **Every app-only behaviour
  is behind this check.** When the page runs in the app, it also sets `html.is-native` and
  `html.is-ios` or `html.is-android`. App-only CSS hangs off these classes, so the web CSS is
  untouched.
- On startup in the app:
  - turn on `viewport-fit=cover`;
  - sync the status bar with the theme;
  - set the keyboard resize mode;
  - hide the splash screen once React has rendered.
- `openExternal(url)` opens the system browser. One delegated click listener sends every external
  `<a target="_blank">` and `window.open` to it, so components need no edits.
- `deliverFile(blob, name)` writes the file to the cache directory, then opens the native share sheet
  (save to Files or Photos, WhatsApp…). It is used by the chat Markdown export and by `ReelPlayer`'s
  `deliverFile`.
- `haptic(kind)` gives light feedback on send, on stop, and when voice mode opens or closes.
- **Android back button:** close the open overlay (voice, settings, profile, lightbox, model menu), then
  the sidebar, then send the app to the background. It never kills the app.
- **App lifecycle:** going to the background stops voice mode and closes the mic. The first frame after
  coming back checks the session.
- **Biometric lock:** an optional setting, off by default and stored on the device. When it is on, the
  app asks for Face ID or the fingerprint when it opens or returns after 5 minutes away.

## 7. Authentication

- **Email and password, register, logout, `/api/auth/me`:** unchanged. The WebView is same-origin, so
  the HttpOnly cookie works. Sessions persist across app restarts through the WebView's persistent
  cookie store. **Verify on both platforms (Phase 3):** Android must flush the cookie store when the app
  pauses.
- **Google (and GitHub in redirect mode) — new app hand-off flow**, added to the backend; the web flow
  stays as is:
  1. The app creates a `state` and a random `verifier`. It opens the **system browser** (Custom Tabs or
     SFSafariViewController) at `/api/auth/google/login?state=…&client=app&challenge=SHA256(verifier)`.
  2. The login endpoint stores the challenge with the state, sets the state cookie in that browser, and
     redirects to Google. The **Google redirect URI does not change**, so no Google Console change is
     needed.
  3. The callback checks the state cookie as today. For `client=app` it stores "this state belongs to
     user X" and returns a page that redirects to **`vascoai://oauth?state=…`**. The page also shows a
     "Retourner à l'application" button, because some browsers block automatic redirects to custom
     schemes. On failure or cancel, it records the error under the state, as `_oauth_failed` does
     today, and redirects to the same deep link. The app then reads the error from
     `/api/auth/oauth/status`.
  4. The app receives the deep link, closes the browser, and calls the new endpoint
     `POST /api/auth/oauth/redeem {state, verifier}` from the WebView. The server checks
     `SHA256(verifier)`, that the state is used only once, and that it is under 5 minutes old. Only then
     does it **create the session** and set the cookie in the WebView.
  - The session token never appears in a URL and is never stored before redemption. Someone who steals
    only the deep link cannot redeem it without the verifier, which never leaves the WebView.
- **GitHub device flow:** unchanged. The app only opens `verification_uri` in the system browser. The
  polling already sets the cookie in the WebView.
- **Sign in with Apple:** see the open questions. Apple guideline 4.8 applies to apps that offer Google
  or GitHub sign-in.
- **Account deletion** already exists (`/api/profile/delete`). Apple requires it in apps.

## 8. Security

- The bridge is reachable only from the production origin: `server.url` with no extra `allowNavigation`
  hosts. Any other host opens in the system browser.
- The plugin set is limited to App, Browser, Share, Filesystem (cache directory only), Haptics,
  StatusBar, Keyboard, SplashScreen, and one biometric plugin. No plugin reads arbitrary files, contacts,
  or location.
- Android: `allowMixedContent` off, cleartext traffic off, `android:allowBackup="false"`.
- The deep link carries only `state`, which is useless without the verifier (§7).
- There are no secrets in this repo. Store signing keys live in GitHub Actions secrets or a local
  keystore that is not committed.
- The backend security middleware, CSRF checks, rate limits, and the Gemini key handling stay as they
  are.

## 9. Builds and release

- **Android:** builds on Windows with Android Studio and Gradle. The release is a signed AAB, first
  uploaded to Play Console internal testing.
- **iOS:** built on a GitHub Actions `macos` runner (or Codemagic), then sent to TestFlight and the App
  Store. This needs an Apple Developer account (99 $/year). A Google Play account costs 25 $ once.
- **App id (designer's call):** `com.vascoai.app`, display name "Vasco AI". The id cannot change after
  the first store upload.
- **Store requirements:**
  - privacy labels and data-safety forms;
  - an account-deletion link;
  - microphone, camera and photos usage strings in French;
  - screenshots.
- **One store release**, once every row of the feature mapping passes on real devices.

## 10. Testing

- **The web stays green:** the existing `pytest` suite, `npm test` in `react-app`, and
  `scripts/e2e_browser.py` run after every change to the VascoAI repo. Browsers are launched with
  `--mute-audio`.
- **New tests:**
  - backend tests for `client=app` and `/api/auth/oauth/redeem`: happy path, wrong verifier, reuse,
    expiry, and an unknown state;
  - unit tests for `native.js`: every function must do nothing on the web.
- **Device test matrix:** every row of [MOBILE_FEATURE_MAPPING.md](MOBILE_FEATURE_MAPPING.md), on one
  real Android phone, the Android emulator, and one iPhone through TestFlight.

## 11. Left to the builder

- Calling plugins through the `@capacitor/*` JS packages (dynamically imported only in the app, versions
  pinned to match this repo) or through `window.Capacitor.Plugins`. Prefer the option that adds nothing
  to the web bundle.
- How the backend stores the challenge and the pending user. The existing `OAuthStateStore` is a
  natural fit.
- Which biometric plugin to use, the icon and splash generation tooling, and the CI details.
- How the offline page looks. It must match the Vasco dark theme and logo and offer a "Réessayer" button.
