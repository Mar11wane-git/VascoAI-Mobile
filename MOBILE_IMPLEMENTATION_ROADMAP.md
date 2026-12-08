# VascoAI Mobile — Implementation roadmap

Follows [MOBILE_ARCHITECTURE.md](MOBILE_ARCHITECTURE.md) (revision 3.3). The rows to verify are in
[MOBILE_FEATURE_MAPPING.md](MOBILE_FEATURE_MAPPING.md).

## Rules for every phase

- **Web checks.** In the `VascoAI` repo, run `pytest` (MySQL and Postgres jobs in CI), `npm test`, the
  `react-app` build, and `scripts/e2e_browser.py` with `--mute-audio`. Desktop screenshots must be
  unchanged.
- **Rollout.** Production keeps **`PWA_ROLLOUT=testers`** from Phase 2 until the Phase 6 approval.
  - Only devices that opened the beta link get the manifest, the service worker, the classes and the
    hints.
  - Every other visitor, desktop or mobile, gets today's site unchanged.
- **Device results** go to `DEVICE_TESTS.md` in this repo, one row per mapping row and device, with the
  date.
- **Nothing is "done"** until it has run on the iPhone 13 and on Android.
- **No phase starts without the owner's go.** That includes Phase 2, which waits for the approval of
  revision 3.3.

## Phases

| # | Phase | Repo | Done when |
|---|---|---|---|
| 1 | **Design**: these three documents, reviewed on branch `docs/mobile-design` | Mobile | The owner and the reviewer approve revision 3.3 |
| 2 | **Flag + installable shell + sign-in check**: `PWA_ROLLOUT` / `PWA_BETA_CODE` / `PWA_BETA_SECRET`, the startup strength check and log redaction; `POST /api/pwa/beta` (rate-limited) with the fragment bootstrap in `main.jsx`; the signed tester cookie; and the 24 h install token in the `start_url` fragment; meta and head-tag injection in `serve_index()`; `/sw.js` and `/manifest.webmanifest` routes; manifest and icons; iOS tags and startup images; `sw.js`; `offline.html`; `pwa.js` (flag, classes, registration, unregister). Then, as a tester, **test the current Google sign-in in the installed app**, and record where links open (Custom Tab, Safari view, or Safari) | VascoAI | Flag, route, path, registration, **device-detection (touch-screen desktops included)**, and worker routing tests green. The "Desktop must stay unchanged" rows pass. With the flag `off`, the HTML is the same as before apart from `<meta name="vasco-pwa" content="off">`: no manifest, no `apple-*` tags. Installs on the iPhone 13 and Android, opens full screen with icon and splash, offline page in airplane mode. **Google sign-in result recorded:** works, or hand-off needed |
| 3 | **Installed-app polish**: safe areas, status bar, keyboard, back button, `deliverFile` (share with `canShare`, then fallbacks) for export, lightbox and reels; offline banner; voice stops on hide or offline | VascoAI | "Chat and agent", "Files and media", and "Offline and errors" rows pass on both devices. Sharing tests green |
| 4 | **Sign-in hand-off**, only if Phase 2 showed it is needed. **First the behaviour-neutral refactor** (`oauth_upsert_identity`, `exchange_*_identity`), with the existing OAuth tests unchanged and green. Then **Migration 6** (`oauth_handoffs` + `idx_oauth_handoffs_expires`, MySQL and PostgreSQL variants; `SCHEMA` / `PG_SCHEMA` untouched), the `maintenance.py` clean-up, `OAuthHandoffStore` with the atomic claim, the cookie-first callback branch, `client=pwa` on the login and callback routes, `/api/auth/oauth/redeem`, and the `vasco_oauth_pending` handling in `pwa.js` | VascoAI (backend + `react-app`) | Migration 6 tests (fresh database, existing database at version 5, re-run without data loss), hand-off, session-creation, cookie-less-callback, and verifier tests green on both databases, including **10 concurrent redeems → exactly one success** and **callback creates no session**. Web sign-in unchanged (e2e). Google and GitHub redirect sign-in work in the installed app on both devices, **including after force-closing the iOS app** during sign-in |
| 5 | **Voice and media on devices**: mic when installed, Live, fallback pipeline, TTS, reels and MP4 export, uploads and camera. Fix what fails | VascoAI | Every "Voice" and media row passes on both devices, or is documented as a platform limit with the owner's OK |
| 6 | **Install experience + hardening**: Android install button, iPhone hint, `INSTALL_GUIDE.md`. Security review (flag and beta code, worker caching, hand-off, headers, the verifier never in URLs or logs). Performance (start time, long chats, memory during voice). Accessibility (touch targets, text scaling) | Both | Review findings fixed. The full matrix re-run passes. **The owner explicitly approves the general release** |
| 7 | **Release**: set `PWA_ROLLOUT=on`. If the server-side `viewport-fit=cover` fallback is in use, the mobile-Safari screenshots from Phase 6 are part of what the owner approves. Install hints appear for mobile visitors. Share the guide | VascoAI (config) + Mobile | Installed from production by a non-tester device on both platforms. Desktop is still unchanged |

## Kill switch (service worker)

There are two levels, from the gentlest:

1. **Flag:** set `PWA_ROLLOUT=off`.
   - The meta says `off`, so `pwa.js` unregisters the worker at the next page load.
   - The manifest answers 404, so nobody new can install the app.
   - Already-installed apps keep opening the site, now without the worker.
2. **Self-destructing worker**, if a broken worker stops pages from loading at all. Deploy a `sw.js`
   that:
   1. deletes every cache;
   2. calls `self.registration.unregister()`;
   3. reloads its open clients.

   Browsers fetch `/sw.js` with `no-cache` at each navigation, so it spreads at the next visit.

A test covers the self-destruct file, and the flag path is covered by the registration tests.

## Later (not in this release)

- **Push notifications:** architecture §9. Background jobs come first.
- **SMS features with httpSMS** (https://github.com/NdoleStudio/httpsms):
  - Vasco's backend sends SMS through an Android phone running the httpSMS app, using its API.
  - This is backend-only; the PWA needs no change.
  - It gets its own design when it starts.
- **A native app** if store accounts ever exist. It sits next to the PWA, not in its place.
