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

- [ ] T1 Keep the old pin as `pin-3e84781a`, check out 256aacf6d in the SDK clone, run its setup (route: delegated,
  user asked for a subagent)
- [ ] T2 `bun exact.mjs update` in the app; commit what it rewrites (route: delegated)
- [ ] T3 Migrate the onboarding swipe to `swipe-follow` (RED: `make check` refuses `swipeleft`; GREEN: compiles and
  the onboarding drag tests pass) (route: delegated)
- [ ] T4 `make check` and every test target; fix only what the new SDK breaks (route: delegated)
- [ ] T5 iOS simulator and Android emulator: data intact, Onboarding swipe both ways, Home and the Up next swipe, Tasks,
  the New Task sheet with the keyboard and the date control, Market Live, Settings, Location (route: delegated)
- [ ] T6 Re-check the known Exact issues on 256aacf6d (route: delegated)
- [ ] T7 README and this doc (route: delegated); merge and push: the user's call

## Acceptance criteria

- `make check` passes; every test target passes with the same counts as on 3e84781a, or the difference is explained.
- The onboarding swipes, the Up next swipe rows, the New Task sheet and Market behave as on 3e84781a on both devices,
  or the difference is recorded.

## Verification

(pending)

## Progress

Branch and this doc created. Next: T1.
