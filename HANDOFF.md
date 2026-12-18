# Handoff: moving Spectra work to Claude Code

Written December 18, 2026. Current release: **1.0.13** (December 18, 2026). `CLAUDE.md` has the permanent notes (preferences, architecture, rules, releasing); this file covers where work left off and how to get set up.

## Where things stand

- `main` matches the 1.0.13 release. Nothing is half-finished or waiting to be pushed.
- Recent releases, all made from the claude.ai chat:
  - **1.0.10:** code cleanup. Removed the unreachable photo barcode reader and an unused quick-add handler; Insights uses `energyTargetFor()` instead of its own copy; workout calories are summed once in `workoutKcal()`.
  - **1.0.11:** speed. `store.food()` re-parsed the whole food library for every entry, so Insights and Add food were slow (about 1 s on the owner's phone, and 12 s+ with a large library). Fixed by caching the parsed library and passing `foods` into `totals()`. 24 screens were checked to render identical text before and after.
  - **1.0.12:** Weightlifting activity chip (3.5 MET), first in the list, before Walking.
  - **1.0.13:** "Copy to another day" for meals and single foods, using the diary calendar (past or future days). Made in Claude Code.

## Open items

None. The earlier list (activity chips keeping typed calories, app design check, small tidy-ups) was Claude's suggestions; the owner doesn't want them. Change only what the owner asks for.

Decided against (don't bring back):
- Energy bar redesign with a separate "over" color (mocked up, declined).
- A backups feature.
- Any AI API inside the app (removed in 1.0.3).

## How the chat and Claude Code split the work

The plan: the owner brings issues and ideas to the claude.ai chat, and Claude Code tests them on the phone, fixes and tweaks, then releases.

- Both sides push to the same repo, so **always `git pull` before starting and push when done.**
- The chat pushes changes **without** changing `VERSION`, so nothing is released untested. Claude Code tests on the phone, then does the version bump and release when the owner says to.
- When something durable changes (a preference, a decision, how a number works), update `CLAUDE.md` so both sides stay in sync. The claude.ai project also has a copy of these notes (`claude/spectra-project-context.md`).

## One-time setup on the computer

Do these once, in order. Claude Code can help with any step.

1. **Install Claude Code** and sign in.
2. **Get the code:** in a terminal, run `git clone https://github.com/m0n0t0ne0ne/spectra.git`, then `cd spectra`, then start Claude Code there with `claude`. It reads `CLAUDE.md` automatically.
3. **Let it push to GitHub:** install the GitHub CLI and run `gh auth login`. Claude Code will need this to push and to watch releases.
4. **Install the Android tools:** Java 17, the Android SDK, and platform-tools (which includes `adb`). The easiest route is installing Android Studio once, which includes all three. Then ask Claude Code to check that `adb version` and `./gradlew --version` (inside `android/`) both work.
5. **Turn on USB debugging on the phone:**
   1. **Settings → About phone** → tap **Build number** seven times.
   2. **Settings → System → Developer options** → turn on **USB debugging**.
   3. Optional: turn on **Stay awake** in the same screen, so the phone doesn't lock during tests while charging.
6. **Connect the phone** by USB, unlock it, and tap **Allow** when it asks to trust the computer (tick "Always allow").
7. **First test:** ask Claude Code to "build a debug version and install it on my phone". A second app called Spectra appears; that's the debug build with empty data. Your real app isn't touched.

## A good first request in Claude Code

> Read HANDOFF.md. Check that adb sees my phone, build and install the debug app, and confirm Chrome DevTools can inspect it. Then time Insights on 7, 30, 90 days and All on my phone.
