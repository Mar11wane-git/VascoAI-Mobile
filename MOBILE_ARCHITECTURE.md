# VascoAI Mobile — Architecture (design)

Status: **revision 2, waiting for approval. No application code is written before approval.**
Date: 2026-12-08
Companion docs: [MOBILE_FEATURE_MAPPING.md](MOBILE_FEATURE_MAPPING.md) · [MOBILE_IMPLEMENTATION_ROADMAP.md](MOBILE_IMPLEMENTATION_ROADMAP.md)

## 1. Intent

Put VascoAI on **iPhone and Android as an installable app** while the web app
(https://vasco-omega.vercel.app, repo `Mar11wane-git/VascoAI`) keeps working as it does today.

Owner's requirements:
- The app is beautiful and premium on a phone, and close to the web: same product, same look, same
  features.
- **No release until everything works.**
- **No Apple Developer and no Google Play account.** These will not be created.
- The test device is an **iPhone 13**. An Android phone or emulator is used for Android.

## 2. Decision: PWA first

**VascoAI becomes a Progressive Web App (PWA).**
- **iPhone:** Safari → Partager → « Sur l'écran d'accueil ».
- **Android:** Chrome → « Installer l'application ».

The installed app opens full screen from its own icon, with its own splash and status bar, and with no
browser bar.

### Approaches considered

| Approach | Verdict |
|---|---|
| **PWA** | **Chosen.** Free, no store, works on both platforms, one codebase, and every web update reaches the app at once. |
| Capacitor app (revision 1 of this doc) | Dropped. Without the two store accounts it cannot be distributed on iOS. On Android it would only be a sideloaded APK with an "unknown source" warning. |
| React Native + Expo | Dropped. Same distribution problem, plus a full UI rewrite. |
| Native iOS through SideStore / AltStore | Dropped. The app expires every 7 days, needs a cloud Mac build, and only runs on the owner's phone. |

The owner and their reviewer approved option A, PWA only. Everything from revision 1 that needs the
native or store layer is **removed**:
- Capacitor and the native shell;
- the bundle id `com.vascoai.app`;
- Sign in with Apple;
- App Store review guidelines 4.2 and 4.8;
- `vascoai://` deep links and Universal / App Links.

A native app can still be built later, next to the PWA, if store accounts ever exist.

## 3. Goals, non-goals, anti-goals

**Goals**
- Installable on iOS (16.4+, tested on iPhone 13) and on Android Chrome.
- Every web feature works in the installed app: email, Google and GitHub sign-in, streaming chat, the
  agent and its tools, history and sync, uploads, images, reels with MP4 export, voice (Live and the
  fallback pipeline), TTS, settings, profile, and usage.
- App feel:
  - icon, splash, and theme colours;
  - safe areas (notch, home bar);
  - the composer never hidden by the keyboard;
  - the Android back button closes overlays before it leaves the app;
  - share and save through the native share sheet;
  - an offline screen;
  - a clear way to install the app.

**Non-goals (first release)**
- **Push notifications.** §9 documents how to add them later.
- Answers that keep generating after the app is closed. A run stops when its stream disconnects, and
  Vercel cannot work after a response ends. This is the same limit as the web today.
- Offline use of Vasco beyond showing the offline screen.
- Any redesign of the web UI.

**Anti-goals (a failure even if it "works")**
- A visible change for **desktop** web users.
- Breaking the rule that `index.html` is never served stale. The server sends it `no-store` on purpose,
  so a stale page never points to deleted `/static/assets` bundles.
- Private data in a cache: no API responses, conversations, sign-in replies, or generated images in
  Cache Storage.
- A session token or access token in any URL.
- An app that looks like "a website saved to the home screen": wrong insets, content under the status
  bar, the keyboard covering the composer, or the back button closing the app from a modal.

## 4. Where the code goes

A PWA has to be served by the same site as the app: the same origin, so the cookie, the manifest and
the service worker work. **So all the code lives in the `VascoAI` repo.** This repo (`VascoAI-Mobile`)
holds:
- the design and roadmap,
- the device test checklist and its results,
- the install guide for users,
- later, notes on the native app if one is ever made.

Changes in `VascoAI`:

```
react-app/
├─ index.html                 + manifest link, theme-color, apple-touch-icon, apple-mobile-web-app-* tags
├─ public/
│  ├─ manifest.webmanifest     new
│  ├─ sw.js                    new (hand-written, no library)
│  ├─ offline.html             new (Vasco dark theme, « Réessayer »)
│  └─ icons/                   new (192, 512, maskable 512, apple-touch 180, iOS startup images)
└─ src/
   ├─ lib/pwa.js               new: detection, install prompt, back button, SW registration, sign-in hand-off
   ├─ pwa.css                  new: every rule under html.is-pwa or html.is-mobile
   └─ small, guarded hooks in AuthPage.jsx (sign-in), App.jsx (export, overlays), settings (install entry)
backend/main.py               + GET /sw.js and GET /manifest.webmanifest (root scope)
                              + sign-in hand-off for the installed app (§6), only if Phase 2 shows it is needed
```

## 5. Isolation: the web stays the web

`pwa.js` runs first and sets classes on `<html>`. Everything PWA-specific hangs off them.

| Class | When | Used for |
|---|---|---|
| `is-pwa` | Running installed: `matchMedia('(display-mode: standalone)')` or `navigator.standalone` | Safe areas, status bar, back button, offline handling, sign-in hand-off |
| `is-mobile` | Touch device in a normal browser: `(pointer: coarse)` and not `is-pwa` | The install hint and the install entry only |
| `is-ios` / `is-android` | Platform detection | Platform tweaks |

**Rules**
- No existing CSS rule is edited. New rules live in `pwa.css`, scoped under these classes.
- On **desktop browsers** none of these classes is set and the service worker is **not registered**.
  The one desktop-visible effect of the new manifest is the browser's own small "install" icon in
  Chrome or Edge's address bar. It is not inside the page.
- `viewport-fit=cover` is switched on at runtime only in `is-pwa`, so mobile Safari's normal layout is
  unchanged.
  - **To verify on the iPhone:** iOS must honour the runtime change.
  - If it does not, the static meta gets `viewport-fit=cover`. The 3 existing `env(safe-area-inset-*)`
    rules then also apply in mobile Safari. That is an improvement, and it must be screenshot-checked.
- The existing test suites and an end-to-end run must pass after every change (roadmap rules).

## 6. Sign-in in the installed app

- **Email and password, register, logout, `/api/auth/me`:** unchanged. The installed app has its own
  persistent cookie store on iOS, and shares Chrome's on Android. The session cookie works in both.
  - To verify: the session survives closing the app and restarting the phone.
- **GitHub device flow:** unchanged. The polling runs in the app itself, so its reply sets the cookie in
  the right place. The verification page opens in the in-app browser sheet.
- **Google (and GitHub redirect mode):** this is the risky part.
  - The current flow opens a popup and the session cookie is set **in the popup**.
  - In an installed iOS app, the popup opens in a separate browser sheet that may **not share cookies**
    with the app. Sign-in would then succeed in the sheet while the app stays signed out.
  - Phase 2 **tests the current flow first** on the iPhone 13 and on Android.
  - If it fails, the **hand-off** below is built. It is used only when `is-pwa`; the web flow is
    unchanged.

**Hand-off flow** (state + PKCE, single use, short life):
1. The app creates `state` (32 random bytes) and a `verifier` (32 random bytes). It keeps the verifier
   in memory only. It opens `/api/auth/google/login?state=…&client=pwa&challenge=BASE64URL(SHA256(verifier))`
   as today, in a popup or browser sheet.
2. `/login` stores the challenge with the state in `COMPLETED_OAUTH_STATES`, which is DB-backed and
   works on Vercel. It sets the state cookie in the sheet and redirects to Google. The **Google redirect
   URI does not change**, so no Google Console change is needed.
3. The callback checks the state cookie exactly as today. For `client=pwa` it **creates no session and
   sets no cookie**. It records "state S → user X, completed", plus the time, and shows « Connecté —
   revenez sur Vasco ». On failure it records the error, as `_oauth_failed` does today.
4. The app is already polling `/api/auth/oauth/status?state=S`. When it sees `completed`, it calls the
   new endpoint `POST /api/auth/oauth/redeem {state, verifier}`.
5. The server checks:
   - `SHA256(verifier)` equals the stored challenge, with a constant-time compare;
   - the state has not been redeemed already, and it is deleted on redemption;
   - the state is less than **5 minutes** old;
   - the request is same-origin, which the existing middleware already enforces.
   Only then does it **create the session** and set the cookie in the app, through the existing
   `_browser_session`.
6. Failures (wrong verifier, reused, expired, unknown) return 400 with a French message. They are
   rate-limited like the other auth routes.

No session or access token ever appears in a URL, a `postMessage`, or the status endpoint. The state
alone is useless without the verifier, and the verifier never leaves the app.

## 7. Service worker (`/sw.js`)

- **Served from `/sw.js`** by a backend route, with `Cache-Control: no-cache`, so its scope is `/`.
  Vite puts public files under `/static/`, whose scope would be too narrow.
- **Registered only** when `is-pwa` or `is-mobile`, in production builds, when supported.
- **Requests the worker handles:**
  - `/static/assets/*` (hashed, immutable): cache-first.
  - Icons, fonts, and `offline.html`: precached at install.
  - Navigations (`/`): **network-first, never cached.** If the network fails, the worker shows
    `offline.html`, never a stale `index.html`.
- **Requests the worker never handles:**
  - **Everything under `/api/`**: SSE streams, uploads, auth, conversations, the TTS reply,
    `/api/image`;
  - WebSockets;
  - cross-origin requests (Google, Gemini Live).
  These are not passed to `respondWith`, so the browser handles them exactly as without a worker.
- **Updates:**
  - Every deploy bumps the cache name. The new worker calls `skipWaiting()` and `clients.claim()`,
    then deletes old caches.
  - This is safe because pages are never served from cache and the assets are content-hashed.
- **Kill switch:** if a worker ever misbehaves, deploy a `sw.js` that deletes every cache and calls
  `registration.unregister()`. It is documented in the roadmap.

## 8. App feel (installed mode)

- **Manifest:**
  - `id: "/"`, `start_url: "/?source=pwa"`, `scope: "/"`, `display: "standalone"`;
  - `background_color` and `theme_color` `#06060b`;
  - name « Vasco AI », short name « Vasco »;
  - icons 192, 512, and maskable 512, made from the Vasco logo.
- **iOS:**
  - `apple-touch-icon` 180;
  - `apple-mobile-web-app-capable`;
  - status bar style `black-translucent`, with content padded by the safe areas;
  - `apple-touch-startup-image` splash images for current iPhone sizes, the iPhone 13 at least.
- **Keyboard:** use `visualViewport` to keep the composer above the keyboard in `is-pwa`.
- **Android back button:** in `is-pwa`, opening an overlay pushes a history entry, so Back closes the
  overlay first, then the sidebar, and then leaves the app. The overlays are voice, settings, profile,
  the lightbox, and the model menu.
- **Share and save:** the chat Markdown export and the image lightbox use `navigator.share({files})`
  when available. `ReelPlayer` already does this on touch screens. Otherwise they fall back to the
  current download.
- **Installing the app:**
  - **Android:** keep the `beforeinstallprompt` event and show « Installer l'application » in the
    settings menu and as a one-time hint.
  - **iPhone Safari:** show a one-time, dismissible hint with the Partager → « Sur l'écran d'accueil »
    steps.
  - Shown only in `is-mobile`, and never once installed.
- **Light haptics** with `navigator.vibrate` on Android when sending and stopping. iOS has none.

## 9. Push notifications later (documented, not built)

- **Requirements:**
  - VAPID keys in the environment;
  - a `push_subscriptions` table, one row per device;
  - a send library such as `pywebpush`;
  - `push` and `notificationclick` handlers in `sw.js`.
- **iOS 16.4+:** push works **only for an installed app**, and permission must be asked from a user tap.
- **Triggers** need work that finishes after the user leaves. Today a run stops on disconnect, and
  Vercel functions end with the response. So a background job system comes first.

## 10. Testing

- **The web stays green:** run `pytest`, `npm test`, the `react-app` build, and `scripts/e2e_browser.py`
  (browsers launched with `--mute-audio`) after every change. Desktop screenshots before and after
  must match.
- **New automated tests:**
  - **`pwa.js`:** with jsdom, desktop sets no classes and registers no worker.
  - **`sw.js` routing:** `/api/*` and navigations are never cached, and `/static/assets` is cache-first.
  - **Backend:** the manifest and worker routes and their headers. If the hand-off is built, also
    redeem success, wrong verifier, reuse, expiry, unknown state, and that `client=pwa` sets no cookie
    in the sheet.
- **Real devices:** every row of [MOBILE_FEATURE_MAPPING.md](MOBILE_FEATURE_MAPPING.md) on the
  **iPhone 13** (installed **and** in Safari) and on Android (installed and in Chrome). Results are
  recorded in this repo.

## 11. Left to the builder

- Icon, splash, and startup-image generation, and the exact list of iPhone sizes beyond the 13.
- How the install hint looks, within the Vasco design system.
- How the overlays share the back-button history entries.
- How the hand-off's pending state is stored inside `OAuthStateStore`.
