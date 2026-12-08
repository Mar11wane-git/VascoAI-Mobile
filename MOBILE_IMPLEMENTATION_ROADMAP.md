# VascoAI Mobile — Implementation roadmap

Follows [MOBILE_ARCHITECTURE.md](MOBILE_ARCHITECTURE.md). The rows to verify are in
[MOBILE_FEATURE_MAPPING.md](MOBILE_FEATURE_MAPPING.md).

**Rules for every phase**
- In the `VascoAI` repo, run the full web suite: `pytest`, `npm test`, the `react-app` build, and
  `scripts/e2e_browser.py` with `--mute-audio`.
- Desktop screenshots must be unchanged.
- Device results are written to `DEVICE_TESTS.md` in this repo.
- Nothing is "done" until it has run on the iPhone 13 and on Android.
- **No announcement or install hint goes live before Phase 6.** The PWA files can be deployed earlier
  because they are invisible on desktop. The hints stay switched off until everything passes.

| # | Phase | Repo | Done when |
|---|---|---|---|
| 1 | **Design**: these three documents, reviewed on branch `docs/mobile-design` | Mobile | The owner approves |
| 2 | **Installable shell + sign-in check**: manifest, icons, iOS tags and startup images, `/manifest.webmanifest` and `/sw.js` routes, `sw.js`, `offline.html`, `pwa.js` detection and classes. Then **test the current Google sign-in on the installed app** | VascoAI | Installs on the iPhone 13 and on Android, opens full screen with icon and splash, offline page in airplane mode, desktop unchanged, worker tests green. **Google sign-in result recorded**: works, or hand-off needed |
| 3 | **Installed-app polish**: safe areas, status bar, keyboard, back button, share or save for export and lightbox, voice stops on hide | VascoAI | The "Chat and agent" and "Files and media" rows pass on both devices |
| 4 | **Sign-in hand-off**, only if Phase 2 showed it is needed: `client=pwa`, `/api/auth/oauth/redeem`, and the `pwa.js` side | VascoAI (backend + `react-app`) | Backend tests (success, wrong verifier, reuse, expiry, unknown state, no cookie in the sheet) green. Web sign-in unchanged. Google and GitHub redirect sign-in work in the installed app on both devices |
| 5 | **Voice and media on devices**: mic in installed mode, Live, fallback pipeline, TTS, reels and MP4 export, uploads and camera. Fix what fails | VascoAI | Every "Voice" and media row passes on both devices, or a row is documented as a platform limit with the owner's OK |
| 6 | **Install experience + hardening**: Android install button, iPhone install hint, `INSTALL_GUIDE.md` for users. Security review (worker caching, hand-off, headers), performance (start time, long chats, memory during voice), accessibility (touch targets, text scaling) | Both | Review findings fixed. The full matrix re-run passes. The owner gives the go |
| 7 | **Release**: switch on the install hints, share the guide | VascoAI + Mobile | Installed by the owner from production on both devices |

## Kill switch (service worker)

If an installed app misbehaves because of the worker, deploy a `sw.js` that:
1. deletes every cache;
2. calls `self.registration.unregister()`;
3. reloads its open pages.

The app then behaves exactly like the website again. A test covers the kill-switch file.

## Later (not in this release)

- **Push notifications:** see architecture §9. Background jobs come first.
- **SMS features with httpSMS** (https://github.com/NdoleStudio/httpsms):
  - Vasco's backend sends SMS through an Android phone running the httpSMS app, using its API.
  - This is backend-only, so the PWA needs no change.
  - It gets its own design when it starts.
- **A native app** if store accounts ever exist. It sits next to the PWA, not in its place.
