# Feature: exact-main-256aacf6d

Locator: `odd/tasks/exact-main-256aacf6d.md` · Engram mirror: `odd/exact-main-256aacf6d/tasks` (project `exact_mobile`)

## Objective

Move the app from Exact `main` 3e84781a (2026-11-20) to Exact `main` 256aacf6d (2026-12-02) and keep every feature
working. Exact has no releases; 256aacf6d is 2367 commits ahead (PRs #1106 to #2947).

## Why

The user asked to update after reviewing what changed (2026-12-02).

## What the new SDK changes for this app (from the 2026-12-02 analysis)

- Breaking: `swiperight`, `swipeleft` and `swipe-direction` are retired (Exact 7803b23d) and refused at compile time.
  The new form is `swipe=action` plus exactly one of `swipe-follow="left"|"right"` (the node follows the finger) or
  `swipe-flick` (the platform's flick). One node cannot follow both ways, so a node needs one wrapper per direction.
  Used by the onboarding content node (`mobile/app.contract`, `swipeleft=swipeNext` and `swiperight=back`, about line
  988); covered by the onboarding tests that drag `onb-content` both ways (`mobile/app.test.contract`, about line 481).
- `bun exact.mjs update` now writes `const commit` into `exact.mjs` (Exact 0f07e4cc8); build verbs warn when the SDK
  checkout differs.
- The native binaries must be rebuilt (schema digests changed).
- To re-test: iOS sheet routes are the platform sheet by default (#1802; `navigationSizing` defaults to `.automatic`);
  iOS scroller, keyboard and grouped-list layout was reworked ("owner layout"); Android permissions are derived from
  modules (f222d2a5c).
- `Date.now()` and `Math.random()` are allowed in data modules since 017c18b02 (LLP 1195). The app keeps passing the
  time as a source argument; changing that is out of scope.

## Scope and constraints

- Branch `chore/exact-main-256aacf6d` from `main` (77ae41b).
- SDK: `~/.exact/exact2` (shallow clone; `origin/main` already fetched at 256aacf6d). Keep the old pin reachable as the
  local branch `pin-3e84781a`. Pin exactly 256aacf6d, not a newer commit.
- The app's own code changes only where the new SDK breaks something.
- TDD: strict (project setting). Runner: `make check`, `make test`, plus `make test-config`, `test-storage`,
  `test-chart`, `test-location`.
- Never run Exact `share` or any `feedback` verb. Never stage `.atl/` files.
- Devices: back up the iOS app's data before running it; on the Android emulator use taps only (no `adb input text` or
  `keyevent`).
- Delivery: work-unit commits on the branch; merge and push are the user's call.

## Tasks

- [x] T1 Keep the old pin as `pin-3e84781a`, check out 256aacf6d in the SDK clone, run its setup (route: delegated,
  user asked for a subagent)
- [x] T2 `bun exact.mjs update` in the app; commit what it rewrites (route: delegated)
- [x] T3 Migrate the onboarding swipe to `swipe-follow` (RED: `make check` refuses `swipeleft`; GREEN: compiles and
  the onboarding drag tests pass) (route: delegated)
- [x] T4 `make check` and every test target; fix only what the new SDK breaks (route: delegated)
- [x] T5 iOS simulator and Android emulator: data intact, Onboarding swipe both ways, Home and the Up next swipe, Tasks,
  the New Task sheet with the keyboard and the date control, Market Live, Settings, Location (route: delegated)
- [x] T6 Re-check the known Exact issues on 256aacf6d (route: delegated)
- [x] T7 README and this doc (route: delegated); merge and push: the user's call
- [x] T8 Onboarding swipe both ways on Android: one node with `pan`/`panrelease` instead of two nested `swipe-follow`
  nodes (route: inline, one file; the user asked for an alternative to accepting the gap)

## Acceptance criteria

- `make check` passes; every test target passes with the same counts as on 3e84781a, or the difference is explained.
- The onboarding swipes, the Up next swipe rows, the New Task sheet and Market behave as on 3e84781a on both devices,
  or the difference is recorded.

## Verification

- T1: SDK clone `~/.exact/exact2`: branch `pin-3e84781a` created at 3e84781a, local `main` fast-forwarded to
  256aacf6d (HEAD 256aacf6d52fa6959d912bc77737ba50bc9e3d65), `bun scripts/exact.mjs setup` with Bun 1.4.2: every check
  `ok`, no warning or failure (47 s). Clone tree clean afterwards.
- T2: `bun exact.mjs update`: rewrote only `mobile/exact.mjs` (adds `const commit = "256aacf6d..."`, a `bun` fallback
  chain and the commit hint in the checkout errors); rebuilt the Contract compiler; "every file names what it uses".
  Commit ea9bb80.
- T3 RED: `make check` on the unchanged `app.contract`: two `lower-unknown-attr` errors, line 988 "`swipeleft` is no
  longer an attribute: an element takes one `swipe` and, beside it, exactly one of `swipe-flick` or `swipe-follow`..."
  and line 989 the same for `swiperight`.
- T3 GREEN: `make check`: `[]`; `make test`: 35 passed, 0 failed (incl. "swiping left and right changes the step").
  Commit 38c5411.
- T4: `make test-config` 3 pass, `make test-storage` 7 pass, `make test-chart` 20 pass, `make test-location` 4 pass.
  Same counts as on 3e84781a (35 / 3 / 7 / 20 / 4). The four "fail fetch" notes on the Market tests are the same as before.
- T5 iOS 26.5 simulator (iPhone 17 Pro), `make ios`, 3 min 3 s: data container backed up first (to the session
  scratchpad, `exact-ios-data-backup/`). Existing data intact: 3 tasks, name "Ada", the photo, Dark appearance. Home with
  Up next; Up next swipe left shows Edit and Delete, swipe right shows Complete; Tasks; New Task sheet (title focused,
  keyboard shown, native calendar opens and sets the date, "Remove Due Date" appears, native time wheel opens; closed
  with X, nothing saved); Market loads and is Live; Settings; "Show my location" shows 40.41680 / -3.70380, 5 m;
  Onboarding via "Show onboarding again": swipe left goes to step 2, swipe right goes back to step 1; Skip returns.
- T5 Android API 35 emulator, `make android`, 3 min 51 s: Home, Tasks (empty before), New Task sheet (title typed by
  taps on Gboard; the keyboard came up as the floating one, so the form with a docked keyboard was not seen), Market Live,
  Settings, Location (system prompt, then 40.41680 / -3.70380, 5 m), Up next swipe left shows Edit and Delete, Delete
  removed the test task "tt" (app back to no tasks). Onboarding: swipe left goes to step 2; swipe right does NOT go back.
- T8 RED: `bun exact.mjs test android --only "swiping left and right"` on the T3 build (emulator-5554): FAIL at line 484
  (the right drag), "no contact is down", `0 passed, 1 failed`.
- T8 GREEN: `Onboarding` keeps `dx` and takes `pan=drag panrelease=release` on `onb-content` (the pattern of Exact's
  `apps/spark`); a release at 64 points or more left calls `swipeNext`, right calls `back`. `make check`: `[]`;
  `make test`: 35 passed, 0 failed; `make android` (incremental, 11.3 s), then the same Android test: `1 passed, 0 failed`.
- T8 devices: Android emulator, `adb shell input swipe` from x >= 300 px: left goes to step 2, right goes back to step 1,
  a 100 px drag stays on the step. iOS simulator (`make ios`; data container backed up first; 3 tasks, "Ada" and the photo
  intact): swipe left goes to step 2, swipe right goes back to step 1; Skip closes it.

## Findings

- Android: onboarding swipe right (Back) no longer works; swipe left (Next) does. Cause in the SDK: the painted
  presenter (`host/painted/src/presenter/swipe.rs`, `swipe_candidate`) takes the nearest ancestor of the touched node
  that has any swipe handler, whatever its direction, so the inner `swipe-follow="left"` node swallows right drags and
  the outer `swipe-follow="right"` node is never reached. iOS and the web tests (35/35) are fine. The old single node
  with both handlers did both ways. `swipe-flick` is no way out: only iOS fires it (`docs/reference.md`). Fixed in T8
  with one `pan`/`panrelease` node; the content no longer follows the finger while it is dragged (the step's entrance
  animation still plays).
- iOS Settings avatar is now a full circle (3e84781a cut it flat at the top and sides).
- iOS New Task: the empty Due date and Due time controls render as blank pills until a value is set (not compared with
  the old build); the date and time pickers work.
- Android: tapping the title field showed the floating Gboard (a stylus-style toolbar) even after force-stopping Gboard;
  "Show on-screen keyboard" in its menu gave a floating keyboard that works by taps. An `adb` swipe starting at x=50 px
  hit the system back gesture and left the app (relaunched with `monkey`); no data was affected.
- Warnings in the builds: no Metal toolchain (SVG filter and Canvas 2D fall back to Core Image / Core Graphics),
  unchanged from before.

## Known Exact issues on 256aacf6d

1. Android `scrollLeft` dropped while hidden: not re-tested; `collection.rs` changed (virtualized lists, reversed axis,
   #2433) but no commit names this issue. The workaround stays.
2. iOS: tapping the visible stub of an open Up next row did not close it (still open after the tap). Same as before.
3. iOS: image inside a native `button`: not re-tested; no fix commit found (3a8bef7e3 is about a button's title).
4. iOS: image in a grouped row keeps its first picture: not re-tested; no fix commit found.
5. Contract maths: `abs`, `sqrt`, `pow` still absent from `docs/reference.md`.
6. `Date.now()`: now allowed in data modules (017c18b02); the app keeps passing the time as an argument.

## Progress

T1 to T8 done; fast-forwarded into `main` and pushed on 2026-12-02 with the user's OK. Not checked: dark mode on
Android, the photo picker, a physical device, `make verify-ios` / `verify-android`.

## Next step

None for this upgrade.
