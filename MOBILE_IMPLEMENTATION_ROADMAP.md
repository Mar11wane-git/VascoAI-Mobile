# VascoAI Mobile — Implementation roadmap

Follows [MOBILE_ARCHITECTURE.md](MOBILE_ARCHITECTURE.md). The rows to verify are in
[MOBILE_FEATURE_MAPPING.md](MOBILE_FEATURE_MAPPING.md).

**Rules for every phase**
- Run the checks for that phase.
- In the VascoAI repo, run the full web suite: `pytest`, `npm test`, a `react-app` build, and
  `scripts/e2e_browser.py` with `--mute-audio`.
- Write down what was done and what remains.
- Nothing is called finished until it has run on a device.
- There is **no store release before Phase 8**, and Phase 8 only starts when every mapping row passes.

| # | Phase | Repo | Done when |
|---|---|---|---|
| 1 | **Audit and design**: these three documents | Mobile | The owner approves the documents |
| 2 | **App shell**: Capacitor project, Android and iOS platforms, `server.url` set to production, offline page, icon and splash, app id `com.vascoai.app`, `vascoai://` scheme | Mobile | Debug app opens Vasco on the Android emulator and on a phone. Offline page shows in airplane mode |
| 3 | **Native layer and mobile polish**: `native.js`, `html.is-native` classes, safe areas, status bar, keyboard, back button, external links, `deliverFile`, lifecycle. Session persistence verified | VascoAI (`react-app`) | Web tests green, with no visible change on the web (compare screenshots). The app passes the "Chat and agent" and "Files and media" rows |
| 4 | **Sign-in hand-off**: `client=app`, `/api/auth/oauth/redeem` (with tests), Google and GitHub in the system browser, plus Sign in with Apple if chosen | VascoAI (backend + `react-app`) + Mobile | Backend tests cover success, wrong verifier, reuse, expiry, and unknown state. Web sign-in unchanged. App sign-in works with Google and GitHub on both platforms |
| 5 | **Voice and media on devices**: mic permission, Live, fallback pipeline, TTS, reels and MP4 export, uploads and camera | Mobile (permissions) + fixes in VascoAI | Every "Voice" row and media row passes on Android and iPhone |
| 6 | **App extras**: haptics, biometric lock and its setting, image share or save | VascoAI + Mobile | The "App-only additions" rows pass |
| 7 | **Hardening**: security review (bridge exposure, deep link, plugin set, Android manifest), performance (start time, scroll on long chats, memory during voice), accessibility (touch targets, font scaling) | Both | Review findings fixed. Full matrix re-run on both platforms |
| 8 | **Release**: signed Android AAB to Play internal testing, then production. iOS through the GitHub Actions macOS runner to TestFlight, then App Store. Store listings, privacy forms, screenshots | Mobile | Both stores approve |

## Open questions for the owner

1. **Sign-in on iPhone (blocks Phase 4).** Apple's guideline 4.8: an iOS app that offers Google or GitHub
   sign-in must also offer an equivalent private option, in practice **Sign in with Apple**. The choices:
   - **a) Add Sign in with Apple.** This is a new provider in the backend and needs the Apple Developer
     account. iPhone users keep Google and GitHub too. **Recommended.**
   - **b) On iOS, show only email and password.** This needs no new backend code, but iPhone users lose
     Google and GitHub.
2. **Accounts and devices (blocks Phases 5 and 8).**
   - Do you have, or will you create, an Apple Developer account (99 $/year) and a Google Play account
     (25 $ once)?
   - Which phone do you test on?
   - Without an iPhone and the Apple account, iOS can only be tested through a friend's iPhone on
     TestFlight.
