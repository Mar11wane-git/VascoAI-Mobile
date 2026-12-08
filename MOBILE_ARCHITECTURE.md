# VascoAI Mobile — Architecture (design)

Status: **revision 3.3, waiting for approval. No application code is written before approval.**
Date: 2026-12-08
Companion docs: [MOBILE_FEATURE_MAPPING.md](MOBILE_FEATURE_MAPPING.md) · [MOBILE_IMPLEMENTATION_ROADMAP.md](MOBILE_IMPLEMENTATION_ROADMAP.md)

**Changes since revision 3.2** (reviewer's points):
- Phone detection now relies on the **platform** (iOS, iPadOS, Android), not on `(pointer: coarse)`. A
  touch-screen desktop (Windows touch laptop, Surface, all-in-one, Chromebook) and an installed desktop
  window stay plain desktop: no class, no worker (§5.2).
- A table-driven detection test covers those desktops next to the phones and tablets (§10). The device
  matrix gains a touch-screen desktop check (feature mapping).

**Changes since revision 3.1** (reviewer's points):
- `oauth_handoffs` is created by **Migration 6** in `backend/migrations.py`, not by editing
  `SCHEMA` / `PG_SCHEMA`. Those are Migration 1, which never runs again on an existing database (§6.3).
  Migration tests are added (§10).
- The beta invite code and secret:
  - minimum strength is enforced and both are redacted from logs;
  - the code and the install token travel in the URL fragment and a POST body, never a query string;
  - the endpoint that receives them is rate-limited (§5.1).

**Changes since revision 3** (reviewer's points):
- `viewport-fit=cover` never reaches non-testers. The fallback is server-side and behind the flag (§5.2).
- The beta code is no longer in the manifest. The manifest carries a signed, short-lived install token,
  and the tester cookie is signed and can be revoked (§5.1).
- The OAuth code is refactored so the hand-off callback creates **no session**. `/redeem` is the only
  place a hand-off session is created, for Google and GitHub alike (§6.3).
- Exact DDL is given for MySQL and for PostgreSQL. All times are computed in SQL (§6.3).
- The callback checks the state cookie before writing **any** result, cancel and provider errors
  included, to a hand-off row (§6.3).
- New tests: the callback creates no session, `/redeem` is the only creator, cookie-less error
  callbacks, the install token, and the viewport (§10).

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

**Environment variables**

| Variable | Value | Role |
|---|---|---|
| `PWA_ROLLOUT` | `off` (default) \| `testers` \| `on` | Who gets the PWA |
| `PWA_BETA_CODE` | random string | The **invite code** given to testers |
| `PWA_BETA_SECRET` | 32 random bytes | HMAC key that signs the tester cookie and the install tokens |

**What the beta protects, and what it does not.** The beta only switches on the PWA files and
interface. Sign-in, data, and every API keep their normal checks. So the invite code, the cookie, and
the tokens are **shareable invitations, not credentials**. The design keeps them short-lived and
revocable, but nobody gains access to anything by sharing them.

The PWA is **enabled for a request** when:
- `PWA_ROLLOUT=on`, or
- `PWA_ROLLOUT=testers` and the request carries a **valid signed** `vasco_pwa_beta` cookie.

**Tester cookie**
- Value: `v1.<expiry>.<HMAC(PWA_BETA_SECRET, "beta|v1|" + expiry)>`.
- Flags: HttpOnly, Secure, `SameSite=Lax`, 90 days.
- Checked with `hmac.compare_digest` and against the expiry.
- **Rotating `PWA_BETA_SECRET` revokes every tester cookie and every install token at once.**

**The invite code and the secret: strength, logging, rate limit**
- **Generation.** Both are generated with `python -c "import secrets; print(secrets.token_urlsafe(32))"`,
  which gives 43 characters.
- **Minimum strength.** At startup the server **treats `PWA_ROLLOUT=testers` as `off`** if
  `PWA_BETA_CODE` is shorter than 32 characters or `PWA_BETA_SECRET` shorter than 43. It logs a warning
  that names the variable, **never its value**.
- **Redaction.** Both names are added to `security.SECRET_ENV_KEYS`, so `security.redact()` masks
  their values in logs, in errors shown to users, and in `error_events`.
- **They never travel in a URL query.** Vercel's request logs record paths with their query strings,
  and so would any proxy. The code and the install token therefore travel in the URL **fragment**
  (`#…`), which browsers never send to the server. Then they are posted in a request **body**.
  - The client's error reports send `location.pathname` only (`errorReporting.js`), so a fragment
    cannot leak there either.
- **Rate limit.** The single endpoint that receives them, `POST /api/pwa/beta`, is limited with the
  existing `ip_rate_limit("pwa-beta", 10, 600)`: 10 attempts per IP per 10 minutes. Failures return the
  same generic 400 every time.

**How testers opt in**
- The invite link is `https://vasco-omega.vercel.app/#pwa-beta=<PWA_BETA_CODE>`.
- A tiny bootstrap at the top of `main.jsx` runs **whatever the flag says**, before error reporting
  starts. If the fragment holds `pwa-beta` or `pwa-install`, it:
  1. removes the fragment with `history.replaceState`;
  2. posts `{code}` or `{install}` to `POST /api/pwa/beta`;
  3. reloads the page if the server accepted it.
- The server compares the code in constant time and sets the signed cookie.
- `#pwa-beta=off` posts `{off: true}`, which clears the cookie.
- **Rotating `PWA_BETA_CODE`** stops new opt-ins without touching existing testers.

**iOS cookie gap → install token, not the invite code.** An app added to the iOS home screen may not
share Safari's cookies, so the installed app needs its own way in.
- `/manifest.webmanifest` is only served to a request that already has a valid tester cookie.
- It builds `start_url` with a fresh **install token in the fragment**:
  `/?source=pwa#pwa-install=<exp>.<nonce>.<HMAC(PWA_BETA_SECRET, "install|"+exp+"|"+nonce)>`.
- The token lives **24 hours**, which covers installing the app and opening it the first time.
- On the first launch of the installed app, the bootstrap posts the token to `/api/pwa/beta`. The
  server checks the signature and the expiry, then sets the tester cookie **in the installed app's own
  store**.
- Later launches carry the same, now-expired token. It is simply ignored, because the cookie is
  already there.
- **The invite code never appears in the manifest.**
- A tester could copy a token out of the manifest and share it. It works for at most 24 hours and only
  opens the beta interface. The owner accepts this for a beta. Rotating `PWA_BETA_SECRET` kills it
  earlier if needed.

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
3. If it is `on`, it decides **what kind of device this is**, from the **platform** and not from the
   input type. A touch screen does not make a phone: Windows touch laptops, Surface devices,
   touch-screen all-in-ones, and Chromebooks all report `(pointer: coarse)` or `maxTouchPoints > 0`.
   So `pointer`, `hover`, and `maxTouchPoints` are **never enough on their own**.

   `isPhoneOrTablet()` is true only when one of these holds:
   - **iOS:** the user agent contains `iPhone`, `iPad`, or `iPod`.
   - **iPadOS in "desktop" mode:** iPadOS 13+ reports itself as a Mac. Only here is a touch signal
     accepted: `navigator.platform === 'MacIntel'` **and** `navigator.maxTouchPoints > 1`. No real Mac
     has a touch screen, so this cannot catch a desktop.
   - **Android:** `navigator.userAgentData?.mobile === true`, or the user agent contains `Android`.
     That covers Android phones and tablets.

   Everything else is **desktop**, whatever its pointer or touch points: Windows, macOS, Linux,
   ChromeOS (`CrOS`), touch screen or not.

   It then sets classes on `<html>`:

   | Class | When | Used for |
   |---|---|---|
   | `is-pwa` | `isPhoneOrTablet()` **and** installed: `matchMedia('(display-mode: standalone)')` or `navigator.standalone` | Safe areas, status bar, back button, offline banner, sign-in hand-off |
   | `is-mobile` | `isPhoneOrTablet()` **and** a normal browser tab, not installed | The install hint and the install entry only |
   | `is-ios` / `is-android` | With `is-pwa` or `is-mobile`, from the same platform checks | Small platform tweaks |

   - **A desktop gets no class, even when installed.** Once the flag is `on` (Phase 7), Chrome or Edge on
     desktop may offer to install the site from its own address bar. An installed desktop window runs in
     standalone mode but is still desktop: no `is-pwa`, no worker, no mobile CSS. It is the normal
     website in its own window.

4. It registers the service worker only when `is-pwa` or `is-mobile` is set, so **never on desktop**,
   touch screen or not, even when the flag is on.
5. **`viewport-fit=cover` never reaches a visitor the flag does not cover.**
   - **First choice:** `pwa.js` adds it at runtime, only in `is-pwa`.
     **To verify on the iPhone 13:** iOS must honour a runtime change of the viewport meta.
   - **Fallback, if iOS ignores the runtime change:** `serve_index()` rewrites the viewport meta to
     `width=device-width, initial-scale=1.0, viewport-fit=cover` in the HTML it sends, **only when the
     PWA is enabled for the request**, like the other head tags (§4).
     - **Before Phase 7**, testers then also see it in mobile Safari: the 3 existing
       `env(safe-area-inset-*)` rules start to apply there. This is screenshot-checked on the iPhone
       13 in Safari.
     - **From Phase 7** (`on`), all mobile visitors get it. That is part of the release the owner
       approves.
   - **`react-app/index.html` keeps its viewport meta unchanged in every case.**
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

**Created by a new versioned migration, Migration 6. It is not added to `SCHEMA` / `PG_SCHEMA`.**

The project uses versioned migrations (`backend/migrations.py`). Each one runs once per database and
is recorded in `schema_migrations`.
- Migration 1 (`_baseline`) runs `db.SCHEMA` / `db.PG_SCHEMA`, the schema as it stood before
  migrations.
- Migrations 2 to 5 came after it.
- On an existing database Migration 1 never runs again, so a table added to `SCHEMA` would never be
  created there.
- `migrations.py` also says never to edit a migration once it has been applied. Changing `SCHEMA`
  changes what Migration 1 does.

The project already added tables this way: `videos` (4) and `error_events` (5). `oauth_handoffs`
follows the same pattern, appended to `MIGRATIONS`:

```python
Migration(
    6, "PWA OAuth hand-offs",
    mysql=["""CREATE TABLE IF NOT EXISTS oauth_handoffs (
        state       VARCHAR(120) NOT NULL PRIMARY KEY,   -- 32 random bytes, base64url
        challenge   CHAR(43)     NOT NULL,               -- BASE64URL(SHA256(verifier)), no padding
        provider    VARCHAR(16)  NOT NULL,               -- 'google' | 'github'
        user_id     VARCHAR(32)  NULL,                   -- set by the callback on success
        error       VARCHAR(300) NULL,                   -- set by the callback on failure (redacted)
        claim_id    CHAR(32)     NULL,                   -- set once, by the single winning redeem
        created_at  DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
        expires_at  DATETIME     NOT NULL
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci"""],
    pg=["""CREATE TABLE IF NOT EXISTS oauth_handoffs (
        state       VARCHAR(120) NOT NULL PRIMARY KEY,
        challenge   CHAR(43)     NOT NULL,
        provider    VARCHAR(16)  NOT NULL,
        user_id     VARCHAR(32)  NULL,
        error       VARCHAR(300) NULL,
        claim_id    CHAR(32)     NULL,
        created_at  TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
        expires_at  TIMESTAMP    NOT NULL
    )"""],
    indexes=[Index("oauth_handoffs", "idx_oauth_handoffs_expires", ["expires_at"])],
)
```

**Indexes and safety**
- The index goes through the existing `Index(...)` helper, not inline DDL:
  - PostgreSQL: `CREATE INDEX IF NOT EXISTS`;
  - MySQL, which has no `IF NOT EXISTS` for indexes: it looks the index up in
    `information_schema.statistics` first.
- `CREATE TABLE IF NOT EXISTS` plus that helper make the migration safe to run against a database where
  the table already exists, for example after a crash between creating the table and recording
  version 6.
- The migration runs at startup under the existing migration lock, so serverless instances starting
  together don't race.

**Elsewhere**
- `tests/test_db.py`'s `EXPECTED_INDEXES` gains `"oauth_handoffs": {"idx_oauth_handoffs_expires"}`.
- `backend/maintenance.py` gains a housekeeping line next to `oauth_states`:
  `DELETE FROM oauth_handoffs WHERE expires_at < NOW() - INTERVAL 1 DAY`.
  It is a backstop to the clean-up done at each insert.

**Times**
- `TIMESTAMP` (without time zone) matches the existing PostgreSQL tables, `oauth_states` and
  `sessions`.
- **Every time is computed in SQL, never in Python:**
  - the insert sets `expires_at = NOW() + INTERVAL 10 MINUTE`;
  - checks use `expires_at > NOW()`.
- `NOW()` is evaluated in the same database for both sides, so the server's or the database's time
  zone cannot skew the comparison.
- The `INTERVAL n MINUTE` form is translated for PostgreSQL by the existing `db._pg_sql()`, as for
  `oauth_states`.
- `user_id` has **no foreign key**: the row lives 10 minutes, and deleting a user must not be blocked
  by it.

Nothing else differs between the two databases. The claim `UPDATE` below is plain SQL that both run
the same way. It is **not** added to
`backend/backup.py`'s `TABLES` allowlist (it is short-lived), only to the « Not backed up » comment
there. A new `db.OAuthHandoffStore` wraps it.

**Refactor needed first: identity without a session.** Today the sign-in functions in
`backend/auth.py` cannot verify a user without logging them in:
- `exchange_google_code_for_session()` and the GitHub exchange (`exchange_github_code_for_session()` →
  shared GitHub profile code) call `oauth_upsert_user()`;
- `oauth_upsert_user()` creates or updates the user and **returns `create_session(...)`** on all three
  of its paths: existing user, new user, and the duplicate-insert race;
- the exchange functions also write `COMPLETED_OAUTH_STATES[state] = completed` themselves.

The refactor separates "who is this" from "log them in". **It changes no behaviour for the web flow or
the device flow.**

| New / changed | Does | Used by |
|---|---|---|
| `oauth_upsert_identity(provider, email, …)` → user row | The current body of `oauth_upsert_user()` (create or update the user, keep an uploaded avatar, handle the duplicate-insert race, log « Création du compte »), **without** `create_session` | Both wrappers below |
| `oauth_upsert_user(...)` | Becomes `create_session(oauth_upsert_identity(...), provider)`. **Same signature and result as today** | Web popup flow, GitHub device flow (unchanged) |
| `exchange_google_identity(code)` / `exchange_github_identity(code)` → user row | The current exchange bodies (code → provider token → profile → email checks → `oauth_upsert_identity`). They **neither create a session nor write `COMPLETED_OAUTH_STATES`** | Hand-off callback, and the two wrappers below |
| `exchange_google_code_for_session(code, state)` / `exchange_github_code_for_session(code, state)` | Become: identity → `create_session` → write `COMPLETED_OAUTH_STATES`. **Same result as today** | Web popup flow (unchanged) |

Existing tests of the web OAuth flow must pass unchanged. That is the proof that the refactor is
behaviour-neutral.

The steps:
1. **Start.** The app opens
   `/api/auth/google/login?state=S&client=pwa&challenge=C` (or `/api/auth/github/login`).
   - The route validates `S` and `C` (format and length).
   - It inserts the row with `INSERT`, not `REPLACE`, so an existing state is rejected.
   - It sets the state cookie and redirects to the provider, as today.
   - The **provider redirect URI does not change.**
2. **Callback.** `_oauth_callback()` gets one branch at its very top: *does `S` have a hand-off row?*
   If not, everything below is skipped and the web flow runs exactly as today.

   If `S` has a hand-off row, the order is strict:
   1. **Check the state cookie first, for every outcome.** That includes success, a user cancel, and
      a provider error.
      - Today's code records `error` results **before** checking the cookie (`_oauth_failed` runs
        first).
      - The hand-off branch does not. If the state cookie is missing or does not match `S`, the
        callback **writes nothing**: no hand-off row update, no `oauth_states` entry. It only shows the
        error page.
      - So a stranger who knows `S` cannot end or poison someone else's sign-in.
   2. **On a provider error or cancel** (with a valid cookie): set `error` with
      `UPDATE oauth_handoffs SET error=%s WHERE state=%s AND user_id IS NULL AND error IS NULL`.
      Then write the `oauth_states` "error" entry, so the app's polling sees it.
   3. **On success:** call `exchange_<provider>_identity(code)`. This creates or updates the user and
      **creates no session**. Then set the user with
      `UPDATE oauth_handoffs SET user_id=%s WHERE state=%s AND user_id IS NULL AND error IS NULL AND expires_at > NOW()`.
      - Only if that update touched 1 row, write the `oauth_states` "completed" entry. The app's
        polling therefore never sees "completed" before the row is ready.
      - If it touched 0 rows (expired, or already set), treat it as an error.
   4. The response **sets no session cookie** in the Safari view or Custom Tab. The page says
      « Connecté — revenez sur Vasco ». Only the state cookie is cleared.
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
   4. Only now **create the session**:
      - load the user by `user_id`;
      - call `create_session(user, provider, **client_info(request))`, so the session list shows the
        installed app's own device;
      - set the cookie in the app through the existing `_browser_session`.

      **This is the only place a hand-off session is ever created.**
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
| Rollout flag | `PWA_ROLLOUT=off`: the meta says `off`, **no manifest or `apple-*` tag in the HTML**, and `/manifest.webmanifest` returns 404. `testers`: off without the cookie, on with a valid signed cookie, off with a tampered or expired one. A wrong beta code sets nothing and gets the same generic 400. `#pwa-beta=off` clears the cookie. `on`: on for everyone. **Rotating `PWA_BETA_SECRET`** invalidates existing cookies. |
| Beta code handling | `POST /api/pwa/beta`: right code → signed cookie. Wrong code → generic 400. The 11th attempt from one IP within 10 minutes → 429. `testers` with a short code or secret → behaves as `off`, and the warning does not contain the value. `security.redact()` masks both values. A request whose **query string** carries `pwa-beta` or `pwa-install` sets nothing: the server only accepts them in the POST body. The bootstrap removes the fragment before any request and before error reporting starts (jsdom). |
| Install token | The manifest is served only with a valid tester cookie. Its `start_url` carries a `pwa-install` token **in the fragment** and **never** `PWA_BETA_CODE`. A valid token → tester cookie set. Expired (> 24 h), tampered, or signed with an old secret → ignored, no cookie. |
| Viewport | `react-app/index.html` keeps `width=device-width, initial-scale=1.0`. Flag off → the served HTML has no `viewport-fit=cover`. The server-side fallback, if enabled, applies **only** to requests where the PWA is on. |
| Routes and paths | `/sw.js`: 200, JS content type, `no-cache`. Manifest content type and icon URLs return 200. The built `frontend/index.html` points to URLs that return 200 (§4). |
| SW registration (jsdom) | Flag off → no registration, and an existing registration is removed. Flag on + mobile → registered with scope `/`. Flag on + installed phone → `is-pwa`. |
| Device detection (jsdom, table-driven: user agent, `userAgentData`, `platform`, `maxTouchPoints`, `pointer` / `hover` / `display-mode` mocked) | **Desktop, no class, no worker:**<br>• Windows desktop with a mouse (`pointer: fine`)<br>• **Windows touch laptop or Surface** (`pointer: coarse`, `hover: none`, `maxTouchPoints: 10`)<br>• **touch-screen all-in-one**<br>• **ChromeOS touch Chromebook** (`CrOS`, `userAgentData.mobile: false`)<br>• Linux with a touch screen<br>• macOS (`MacIntel`, `maxTouchPoints: 0`)<br>• **desktop installed app** (Windows, `display-mode: standalone`)<br>**Phone or tablet:**<br>• iPhone Safari → `is-mobile is-ios`, worker registered<br>• iPhone installed → `is-pwa is-ios`<br>• iPad with an iPad UA → `is-mobile is-ios`<br>• **iPadOS desktop mode** (`MacIntel`, `maxTouchPoints: 5`) → `is-mobile is-ios`<br>• Android Chrome (`userAgentData.mobile: true`) → `is-mobile is-android`<br>• Android tablet (`Android` UA, `userAgentData.mobile: false`) → `is-mobile is-android`<br>• Android installed → `is-pwa is-android` |
| SW routing (unit) | `/api/*`, `/sw.js`, the manifest, and cross-origin requests are never answered by the worker. Navigation failure → `offline.html`. Navigations are never written to the cache. `/static/assets` is cache-first. |
| Hand-off (backend, **MySQL 8 and Postgres 16 in CI**) | Success. Wrong verifier → 400 and the state is burned (a retry with the right verifier also fails). Reuse → 400. Expired (past `expires_at`) → 400. Unknown state → 400. Duplicate start with the same state → rejected. **Concurrency:** 10 simultaneous redeems of one state → exactly one 200 and nine 400s. |
| Migration 6 (backend, **MySQL 8 and Postgres 16 in CI**) | **Fresh database:** `migrate()` from nothing applies 1 to 6; `oauth_handoffs` and `idx_oauth_handoffs_expires` exist; `status()` reports 6 as current and latest. **Existing database at version 5:** simulated by dropping `oauth_handoffs` and deleting version 6 from `schema_migrations`; `migrate()` then returns exactly `[6]`, and the table and index exist. **Re-run:** after inserting a hand-off row, `migrate()` returns `[]` and the row is still there. Calling Migration 6's `apply()` again on the existing table (a crash before version 6 was recorded) raises nothing and keeps the row. `EXPECTED_INDEXES` includes the new index. `maintenance` deletes hand-off rows that expired more than a day ago and keeps live ones. |
| Session creation (backend, both databases) | **The hand-off callback creates no session:** the `sessions` row count is unchanged after a successful callback, and the response has no session `Set-Cookie`. **`/redeem` is the only creator:** exactly one new `sessions` row, for the right user, carrying the redeem request's user agent. The refactor is behaviour-neutral: the existing web OAuth and device-flow tests pass unchanged, and `oauth_upsert_user()` still returns a session. |
| Callback without the state cookie (backend) | A provider error or cancel, **and** a success, arriving with a missing or mismatched state cookie → the hand-off row is unchanged, no `oauth_states` entry is written, and no user is created or updated. With a valid cookie: error → `error` set and "error" status; success → `user_id` set and "completed" written **after** the row update. |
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
