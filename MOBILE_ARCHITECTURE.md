# VascoAI Mobile — Architecture (design)

Status: **revision 3, waiting for approval. No application code is written before approval.**
Date: 2026-12-08
Companion docs: [MOBILE_FEATURE_MAPPING.md](MOBILE_FEATURE_MAPPING.md) · [MOBILE_IMPLEMENTATION_ROADMAP.md](MOBILE_IMPLEMENTATION_ROADMAP.md)

**Changes since revision 2** (reviewer's points):
- atomic single-use redemption in its own table (§6.3);
- the verifier survives the app being suspended or killed (§6.4);
- real deployment paths (§4);
- the PWA is off for the public and on for testers only, through a flag, until Phase 6 (§5). The PWA
  head tags are injected by the server only when the flag is on (§4);
- correct wording for how links open from an installed PWA (§6.1);
- `canShare` checks with fallbacks, and offline handling inside an open page (§8);
- new tests (§10).

## 1. Intent

Put VascoAI on **iPhone and Android as an installable app** while the web app
(https://vasco-omega.vercel.app, repo `Mar11wane-git/VascoAI`) keeps working as it does today.

Owner's requirements:
- The app is beautiful and premium on a phone, and close to the web: same product, same look, same
  features.
- **No release until everything works.**
- **No Apple Developer and no Google Play account.** These will not be created.
- Tested on an **iPhone 13**, and on an Android phone or emulator.

## 2. Decision: PWA first

**VascoAI becomes a Progressive Web App.**
- **iPhone:** Safari → Partager → « Sur l'écran d'accueil ».
- **Android:** Chrome → « Installer l'application ».

The installed app opens full screen from its own icon, with its own splash and status bar, and with no
browser bar.

| Approach | Verdict |
|---|---|
| **PWA** | **Chosen**, and approved by the owner and the reviewer. Free, no store, both platforms, one codebase, and every web update reaches the app at once. |
| Capacitor (revision 1) | Dropped. It cannot be distributed on iOS without store accounts. On Android it is only a sideloaded APK. |
| React Native + Expo | Dropped. Same distribution problem, plus a UI rewrite. |
| SideStore / AltStore | Dropped. The app expires every 7 days and runs only on the owner's phone. |

Removed from revision 1: Capacitor, the bundle id, Sign in with Apple, App Store guidelines, and custom
deep links. A native app can still be built later, next to the PWA.

## 3. Goals, non-goals, anti-goals

**Goals**
- Installable on iOS 16.4+ (tested on iPhone 13) and on Android Chrome.
- Every web feature works in the installed app: email, Google and GitHub sign-in, streaming chat, the
  agent and tools, history and sync, uploads, images, reels and MP4 export, voice (Live and the
  fallback pipeline), TTS, settings, profile, and usage.
- App feel: icon, splash, theme colours, safe areas, a keyboard-safe composer, the Android back button
  closing overlays first, the native share sheet, an offline screen and offline banner, and a clear way
  to install the app.

**Non-goals (first release)**
- Push notifications (§9 explains how to add them).
- Answers that keep generating after the app is closed (same limit as the web, and Vercel).
- Offline use beyond the offline screen.
- Any redesign of the web UI.

**Anti-goals (a failure even if it "works")**
- Any change for **desktop** users, or for **mobile visitors who are not testers** before Phase 6.
- Breaking the rule that `index.html` is never served stale (the server sends it `no-store`).
- Private data in Cache Storage: no API responses, conversations, sign-in replies, or generated images.
- A session token, access token, or PKCE verifier in any URL or log.
- An app that feels like a bookmarked website: wrong insets, content under the status bar, the keyboard
  over the composer, or Back closing the app from a modal.

## 4. Where the code goes, and the real paths

All code lives in the **`VascoAI` repo**: a PWA must be served by the same origin as the app.
This repo (`VascoAI-Mobile`) holds the design, the roadmap, `DEVICE_TESTS.md` (results), and
`INSTALL_GUIDE.md` (for users).

**How the site is built and served today**
- `react-app/vite.config.js` builds into **`frontend/`** (`outDir: '../frontend'`), with
  **`base: '/static/'`**.
- Files in `react-app/public/` are copied to the root of `frontend/`.
- FastAPI mounts **`frontend/` at `/static`** (`app.mount("/static", StaticFiles(...))`). A public
  file `x` is therefore served at **`/static/x`**.
- **`/`** is served by `serve_index()` from **`frontend/index.html`**, with
  `Cache-Control: no-store`.
- On Vercel, every request reaches FastAPI through `index.py`. `vercel.json` adds long-cache headers on
  `/static/assets/*`.

**What gets added**

| File (source → build) | Served at | How |
|---|---|---|
| `react-app/public/sw.js` → `frontend/sw.js` | **`/sw.js`** | New FastAPI route `GET /sw.js`: `FileResponse(frontend/sw.js)`, `application/javascript`, `Cache-Control: no-cache`. Served at the root so its **scope is `/`**. It is also reachable at `/static/sw.js` through the mount, but nothing ever registers that URL (its scope would be only `/static/`). |
| `react-app/public/manifest.webmanifest` → `frontend/manifest.webmanifest` | **`/manifest.webmanifest`** | New route `GET /manifest.webmanifest`, `application/manifest+json`, `Cache-Control: no-cache`. It answers **404 unless the PWA is enabled for this request** (§5). |
| `react-app/public/icons/*` → `frontend/icons/*` | `/static/icons/*` | Existing mount. The manifest uses **absolute** icon URLs: `/static/icons/icon-192.png`, `icon-512.png`, `icon-maskable-512.png`. |
| `react-app/public/offline.html` → `frontend/offline.html` | `/static/offline.html` | Existing mount. Precached by the service worker. |
| PWA head tags | `/` | **Not written into `react-app/index.html`.** `serve_index()` injects them into the HTML it already reads, **only when the PWA is enabled for the request** (§5):<br>• `<meta name="vasco-pwa">`<br>• `<link rel="manifest" href="/manifest.webmanifest">`<br>• `apple-touch-icon` (180)<br>• `apple-mobile-web-app-capable`<br>• `apple-mobile-web-app-status-bar-style`<br>• `apple-touch-startup-image`<br>They use absolute URLs (`/static/icons/…`), so Vite's base rewriting never touches them. Without this, a non-tester who adds the site to the iOS home screen by hand would already get standalone mode. |
| `react-app/src/lib/pwa.js`, `src/pwa.css` | in the bundle | New. `pwa.css` rules are scoped under the `<html>` classes of §5. |

Two checks guard these paths:
- **Path test:** every URL in the injected tags and in the manifest (icons, startup images) answers 200
  from FastAPI after `npm run build`.
- **The PWA is tested on the built app**, served by FastAPI or production, not on the Vite dev server.
  `serve_index()` does not run there, and the dev base is `/`.

## 5. Isolation and rollout flag

### 5.1 Server-side flag

Environment variable `PWA_ROLLOUT` = `off` (default) | `testers` | `on`, plus `PWA_BETA_CODE`, a
random secret.

The PWA is **enabled for a request** when:
- `PWA_ROLLOUT=on`, or
- `PWA_ROLLOUT=testers` and the request carries the cookie `vasco_pwa_beta=1`.

**How testers opt in**
- Opening `/?pwa-beta=<PWA_BETA_CODE>` sets `vasco_pwa_beta=1` (HttpOnly, Secure, `SameSite=Lax`,
  90 days). `/?pwa-beta=off` clears it.
- The code is compared in constant time. A wrong code does nothing. The page strips the parameter from
  the address bar at once with `history.replaceState`.
- **iOS cookie gap:** an app added to the iOS home screen may not share Safari's cookies. So, for
  testers only, the manifest's `start_url` carries the code: `/?source=pwa&pwa-beta=<code>`. The first
  launch of the installed app then sets the cookie in its own store. The manifest is only ever served
  to testers, so the code never reaches the public.

**What the flag controls**
- `serve_index()` injects `<meta name="vasco-pwa" content="on|off">` into the HTML, plus the PWA head
  tags of §4 **only when on**. It already reads the file into a string and sends it `no-store`.
- `/manifest.webmanifest` answers 404 when the PWA is off, so Chrome never offers installation to the
  public.

**Why a flag rather than a staging site.** Vercel preview URLs are other origins. Google sign-in would
need extra redirect URIs and a second `APP_URL`, and the test would no longer exercise the real
sign-in. Testing on production behind a flag tests the real thing and stays invisible to everyone
else.

### 5.2 Client side (`pwa.js`)

1. It reads the `vasco-pwa` meta. **If it is not `on`, it does nothing.** No classes, no worker, no
   hints.
2. It also cleans up: if a Vasco service worker is still registered, for example a tester who left the
   beta, it unregisters it. This doubles as a kill switch (roadmap).
3. If it is `on`, it sets classes on `<html>`:

   | Class | When | Used for |
   |---|---|---|
   | `is-pwa` | Installed: `matchMedia('(display-mode: standalone)')` or `navigator.standalone` | Safe areas, status bar, back button, offline banner, sign-in hand-off |
   | `is-mobile` | Touch device in a normal browser: `(pointer: coarse)` and not `is-pwa` | The install hint and the install entry only |
   | `is-ios` / `is-android` | Platform | Small platform tweaks |

4. It registers the service worker only in `is-pwa` or `is-mobile`. **Never on desktop**, even when the
   flag is on.
5. `viewport-fit=cover` is switched on at runtime only in `is-pwa`.
   - **To verify on the iPhone 13:** iOS must honour the runtime change.
   - If it does not, the static meta gets it. The 3 existing `env(safe-area-inset-*)` rules then also
     apply in mobile Safari, which must be screenshot-checked.
6. No existing CSS rule is edited. All new rules live in `pwa.css` under these classes.

## 6. Sign-in in the installed app

### 6.1 What stays as it is

- **Email and password, register, logout, `/api/auth/me`:** unchanged. The installed app has a
  persistent cookie store: its own on iOS, Chrome's on Android.
  - To verify: the session survives closing the app and rebooting.
- **How links open from an installed PWA.** A PWA has no browser of its own; the operating system
  decides. Phase 2 records the actual behaviour on the iPhone 13 and on Android in `DEVICE_TESTS.md`.
  - **Android (Chrome PWA):** a link outside the app's scope, or `window.open`, opens in a Chrome
    Custom Tab over the app, or in a normal Chrome tab. Closing it (✕ or Back) returns to the app.
  - **iOS (home-screen app):** `window.open` and links outside the scope open either in an in-app Safari
    view over the app (closed with « OK »/« Terminé ») or in Safari itself. In the latter case the user
    returns through the app switcher. This view may **not share cookies** with the installed app.
- **GitHub device flow:** unchanged. No redirect back is needed:
  1. The app shows the code and copies it.
  2. It opens `verification_uri` with `window.open`, which behaves as described above.
  3. It keeps polling `/api/auth/github/device/poll` itself.
  4. The poll reply sets the session cookie **in the app's own store**.

  iOS may pause the app while the user is in Safari. So when the app becomes visible again
  (`visibilitychange`), it polls at once.

### 6.2 Google (and GitHub redirect mode): test first

Today the session cookie is set **in the popup**. On iOS that popup is the Safari view, which may not
share cookies with the app, so sign-in would succeed there while the app stays signed out.

**Phase 2 tests the current flow** on both devices.
- If it works, nothing below is built.
- If not, the hand-off below is built. It runs only in `is-pwa`. The web flow is untouched.

### 6.3 Hand-off flow: storage and atomic single use

**A new table, `oauth_handoffs`.** The hand-off cannot use `oauth_states`: the existing callback
(`auth.py`) overwrites that row with `{"status": "completed"}`, which would erase the challenge, and
`OAuthStateStore` has no atomic consume.

```
oauth_handoffs
  state        VARCHAR(120) PRIMARY KEY      -- 32 random bytes, base64url
  challenge    CHAR(43)     NOT NULL         -- BASE64URL(SHA256(verifier)), no padding
  provider     VARCHAR(16)  NOT NULL         -- 'google' | 'github'
  user_id      VARCHAR(32)  NULL             -- set by the callback on success
  error        VARCHAR(300) NULL             -- set by the callback on failure (redacted)
  claim_id     CHAR(32)     NULL             -- set once, by the single winning redeem
  created_at   DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP
  expires_at   DATETIME     NOT NULL         -- created_at + 10 minutes
```

It is added to the MySQL and Postgres schemas the way `oauth_states` is. It is **not** added to
`backend/backup.py`'s `TABLES` allowlist (it is short-lived), only to the « Not backed up » comment
there. A new `db.OAuthHandoffStore` wraps it.

The steps:
1. **Start.** The app opens
   `/api/auth/google/login?state=S&client=pwa&challenge=C` (or `/api/auth/github/login`).
   - The route validates `S` and `C` (format and length).
   - It inserts the row with `INSERT`, not `REPLACE`, so an existing state is rejected.
   - It sets the state cookie and redirects to the provider, as today.
   - The **provider redirect URI does not change.**
2. **Callback.** The state cookie is checked exactly as today. For a state that has a hand-off row:
   - **no session is created and no cookie is set** in the Safari view or Custom Tab;
   - the callback sets `user_id`, or `error`, with `UPDATE … WHERE state=S AND user_id IS NULL AND error IS NULL`;
   - the page says « Connecté — revenez sur Vasco ».
   The existing `oauth_states` "completed" or "error" entry is still written, so status polling keeps
   working.
3. **Redeem: `POST /api/auth/oauth/redeem {state, verifier}`.** The same-origin check is the existing
   middleware; the rate limit works like the other auth routes.
   1. **Claim atomically**, the same statement on MySQL 8 and Postgres 16, neither of which needs
      `RETURNING`:
      ```sql
      UPDATE oauth_handoffs SET claim_id = :random_id
       WHERE state = :state AND claim_id IS NULL AND user_id IS NOT NULL AND expires_at > NOW()
      ```
      Exactly one concurrent request sees `rowcount == 1`. Every other request sees 0 and gets a 400.
      This is the `consume()` operation. It holds because of the row lock taken by the `UPDATE`
      itself, with no separate read before it.
   2. Read the row `WHERE claim_id = :random_id`, then **delete it**. The state can never be used
      again, whatever happens next.
   3. Check `BASE64URL(SHA256(verifier)) == challenge` with `secrets.compare_digest`. **A wrong verifier
      burns the state:** it was claimed and deleted in steps 1 and 2. That gives one attempt per state
      and no brute force.
   4. Only now **create the session** for `user_id` and set the cookie in the app, through the existing
      `_browser_session`.
   5. Errors return 400 with a French message and never say which check failed: unknown, expired,
      reused, wrong verifier, or a provider error.
4. **Clean-up.** Every insert deletes rows with `expires_at < NOW()`, as `oauth_states` does.
   Expiry: **10 minutes** from the start. That covers a Google sign-in with 2-step verification, and
   the row is useless afterwards.

### 6.4 Keeping the verifier when iOS suspends or kills the app

`sessionStorage` is **not enough**: it is wiped when iOS terminates the home-screen app while the user
is in Safari. The verifier is kept in **`localStorage`**, under one key, for a short time:

```
vasco_oauth_pending = { state, verifier, provider, expiresAt }   // expiresAt = now + 10 min, matches the server
```

- **Written** just before the Safari view or tab opens.
- **Read** on every app start and on every `visibilitychange` to visible.
  - If an entry exists and has not expired: **resume**. Poll `/api/auth/oauth/status?state=…`. On
    `completed`, redeem. On `error`, show it.
  - If it has expired: **delete it** and show « Connexion interrompue, réessayez ».
- **Deleted** right after a successful redeem, after any redeem error, on expiry, on cancel, and on
  logout.
- Never placed in a URL, never logged, and never sent anywhere except the body of `/redeem`, over
  HTTPS and same-origin.

**Why `localStorage` is acceptable here.** Script on the page could read it, but script on the page
can already act as the user. The value lives at most 10 minutes, and it is useless without a state that
has finished sign-in and has not been redeemed. On the server, the matching row lives at most
10 minutes and is single use.

## 7. Service worker (`/sw.js`)

- **Registered** with `navigator.serviceWorker.register('/sw.js', { scope: '/' })`, only when §5.2
  allows it.
- **Requests the worker handles:**
  - `/static/assets/*` (content-hashed): cache-first.
  - `/static/icons/*`, `/static/offline.html`, and the Google Fonts CSS and font files:
    stale-while-revalidate. They are precached at install.
  - Navigations (`/`): **network-first and never cached.** On a network failure the worker shows
    `/static/offline.html`, never a stale `index.html`.
- **Requests the worker never handles:**
  - **everything under `/api/`**: SSE, uploads, auth, conversations, TTS, `/api/image`;
  - `/sw.js` and `/manifest.webmanifest`;
  - WebSockets;
  - every other cross-origin request (Google sign-in, Gemini Live).
  For these the worker does not call `respondWith`, so the browser behaves exactly as without it.
- **Updates:**
  - The cache name contains the build id, which the build injects.
  - The new worker installs, calls `skipWaiting()` and `clients.claim()`, and deletes old caches.
  - This is safe because pages are never served from cache and the assets are hashed.
- **Kill switch:** see the roadmap. `pwa.js` also unregisters the worker whenever the flag says `off`.

## 8. App feel, sharing, offline

**Manifest**
- `id: "/"`, `start_url: "/?source=pwa"` (plus the tester code during testing, §5.1), `scope: "/"`,
  `display: "standalone"`;
- background and theme `#06060b`;
- « Vasco AI » / « Vasco »;
- the icons of §4.

**iOS:** `apple-touch-icon` 180, status bar `black-translucent` with safe-area padding, and
`apple-touch-startup-image` for current iPhone sizes, at least the iPhone 13.

**Keyboard:** in `is-pwa`, `visualViewport` keeps the composer above the keyboard.

**Android back button:** in `is-pwa`, opening an overlay pushes a history entry. Back closes, in order:
the overlay (voice, settings, profile, lightbox, model menu), then the sidebar, then the app.

**Sharing and saving files.** One helper, `deliverFile(blob, name)`, used by:
- the chat Markdown export;
- the image lightbox (new « Partager / Enregistrer » button);
- `ReelPlayer`, whose own `deliverFile` already prefers share on touch screens.

It tries, in order:
1. **`navigator.canShare?.({ files: [file] })` is true** → `navigator.share({ files: [file] })`. A
   cancel (`AbortError`) is not an error and gives no fallback.
2. **Share unavailable, or it throws something else** → the current download (`<a download>` with a
   blob URL). This works in Android Chrome and in iOS Safari outside the installed app.
3. **Installed iOS app with no share** → open the file in a new view (the blob URL, or the image or
   video URL), with « Appuyez longuement pour enregistrer ». For the Markdown export, also copy the
   text to the clipboard with a toast.

**Offline**
- **`offline.html`** covers only **navigations that fail**: opening the app with no network.
- **Inside an already open page** the worker plays no part. API calls fail as they do today:
  - `api.js` returns `ApiError` code `offline` or `network` with French messages;
  - streams have a 60 s stall detector;
  - the UI shows these errors where it already does.
- `pwa.js` adds, in `is-pwa` and `is-mobile`:
  - an « Hors ligne » banner on the `offline` event, removed on `online`;
  - voice mode closes with a message if the connection drops.

**Installing the app**
- **Android:** keep `beforeinstallprompt` and show « Installer l'application » in the settings menu and
  as a one-time hint.
- **iPhone Safari:** a one-time hint showing Partager → « Sur l'écran d'accueil ».
- Only in `is-mobile`, never once installed. **During testing, shown to testers only**, because the flag
  gates everything.

**Haptics:** `navigator.vibrate` on Android when sending and stopping. iOS has none.

## 9. Push notifications later (documented, not built)

- **Requirements:**
  - VAPID keys;
  - a `push_subscriptions` table, one row per device;
  - a send library such as `pywebpush`;
  - `push` and `notificationclick` handlers in `sw.js`.
- **iOS 16.4+:** push works **only for an installed app**, and permission is asked from a user tap.
- **Triggers:** they need work that finishes after the user leaves. Today a run stops on disconnect,
  and Vercel functions end with the response, so a background job system comes first.

## 10. Testing

**The web stays green.** After every change, run:
- `pytest`;
- `npm test`;
- the `react-app` build;
- `scripts/e2e_browser.py`, with browsers launched with `--mute-audio`.

Desktop screenshots before and after must match.

**New automated tests**

| Area | Test |
|---|---|
| Rollout flag | `PWA_ROLLOUT=off`: the meta says `off`, **no manifest or `apple-*` tag in the HTML**, and `/manifest.webmanifest` returns 404. `testers`: off without the cookie, on with it. A wrong beta code sets nothing. `?pwa-beta=off` clears the cookie. `on`: on for everyone. |
| Routes and paths | `/sw.js`: 200, JS content type, `no-cache`. Manifest content type and icon URLs return 200. The built `frontend/index.html` points to URLs that return 200 (§4). |
| SW registration (jsdom) | Flag off → no registration, and an existing registration is removed. Flag on + desktop (`pointer: fine`, not standalone) → no registration and no classes. Flag on + mobile → registered with scope `/`. Flag on + standalone → `is-pwa`. |
| SW routing (unit) | `/api/*`, `/sw.js`, the manifest, and cross-origin requests are never answered by the worker. Navigation failure → `offline.html`. Navigations are never written to the cache. `/static/assets` is cache-first. |
| Hand-off (backend, **MySQL 8 and Postgres 16 in CI**) | Success. Wrong verifier → 400 and the state is burned (a retry with the right verifier also fails). Reuse → 400. Expired (past `expires_at`) → 400. Unknown state → 400. Callback with `client=pwa` sets no session cookie. Duplicate start with the same state → rejected. **Concurrency:** 10 simultaneous redeems of one state → exactly one 200 and nine 400s. |
| Verifier persistence (jsdom) | A pending entry survives a reload, and the app resumes and redeems. Expired entry → deleted, with the "interrompue" message. Entry deleted after success, after error, and on logout. **Lost verifier** (entry removed during sign-in) → no session, a clean error, and the server row expires. The verifier never appears in a URL or a `console` call. |
| Sharing (jsdom) | `canShare` true → share. `AbortError` → no fallback. `canShare` false → download. Installed iOS without share → new view (+ clipboard for `.md`). |

**Real devices:** every row of [MOBILE_FEATURE_MAPPING.md](MOBILE_FEATURE_MAPPING.md) on the
**iPhone 13** (installed **and** in Safari) and on Android (installed and in Chrome). Results go in
`DEVICE_TESTS.md`.

## 11. Left to the builder

- Icon, splash, and startup-image generation, and the iPhone sizes beyond the 13.
- How the install hint and the offline banner look, within the Vasco design system.
- How the overlays share the back-button history entries.
- How the build id reaches `sw.js`: a Vite plugin, or a build step that writes it.
