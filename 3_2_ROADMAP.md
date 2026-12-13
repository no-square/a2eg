# BE 3.3 Roadmap

Updated: 2026-12-14

Current release: [BE 3.3-HF1](https://github.com/no-square/a2eg/releases/tag/v3.3-HF1). Source snapshot: [3.3-HF1 source release](https://github.com/no-square/a2eg/releases/tag/v3.3-HF1_sc). This document retains its existing `3_2_ROADMAP.md` URL so older links continue to work.

## Status guide

- **Implemented / packaged:** code is present in the current build; this does not certify every gameplay scenario.
- **Published:** the release is present on GitHub.
- **Pending live acceptance:** needs a controlled in-game test or further user evidence.
- **Open investigation:** a symptom is known; its exact cause or correction is not established.
- **Out of scope:** not committed to the current release.

BE and BA2 are separate products. Implementation and testing do not automatically transfer between them.

## Implemented and packaged — inherited 3.2 corrections

### Gathering and flight transitions

- [x] Skip/defer a resource that disappears during approach or before interaction without stopping all F9 gathering; do not invent a gathering attempt.
- [x] Use the close Odyle approach: 1.5 m stop and 2 m interaction envelope.
- [x] Land after a bounded no-target airborne search instead of hovering until FP is depleted.
- [x] Separate minimum takeoff FP from low-FP Resume FP and timed batch pauses.
- [x] Record mid-air V cancellation separately from falling/touchdown and wait for confirmed Ground on playback.
- [x] Preserve older route loading without inventing flight events missing from old recordings.

### Gather Along Route and remounting

- [x] Gather selected live ground resources and Odyle along route corridors with forward lookahead and recorded-action order.
- [x] Support mixed XYZ flight corridors and route-local FP recovery.
- [x] Preserve unknown map-waypoint altitude during selection/rejoin; keep recorded-path altitude checks.
- [x] Request landing within 4 m total XYZ distance of a selected ground resource, without a separate safe-height trigger, and confirm Ground before gathering.
- [x] Correct map-created route rejoin loops and false altitude/geometric rejection caused by unknown map height.
- [x] Preserve optional remount intent after vanished or partial Odyle gathering and FP recovery.
- [x] Retain settling, recorded-C suppression and flight-continuation exclusions.

**User feedback:** the original map-route rejoin and selection problems were reported resolved. The later disappearance/partial-gathering/FP-recovery remount correction is implemented; complete acceptance of those follow-up cases remains pending.

## Implemented and packaged — 3.3

### FP-based loop restart

- [x] Keep timed repetition and add per-route Restart when FP is ready, default 95%.
- [x] Request landing and require stable Ground before the next lap.
- [x] Wait for readable FP meeting the configured threshold; keep takeoff and mid-route Resume FP independent.
- [x] Apply a minimum 30-second empty-lap cooldown, or the longer configured timeout, when no completed gathering node was observed.
- [x] Preserve cycle limits, recorded order, pause/stop and world/player guards.
- [x] Save new settings in route schema 8; load schemas 1–7 with timed defaults.

**Compatibility:** older executables cannot read schema-8 saves. Keep route backups before saving or downgrading. Full FP does not predict node respawn; an observed completed node does not prove loot received.

### Reliability and diagnostics

- [x] Share stable Ground/Idle takeoff readiness across F9 and recorded routes.
- [x] Complete pending landing cleanup during FP recovery and reset readiness around conflicting actions.
- [x] Require settled Ground/Idle and released owned input before optional mounting.
- [x] Preserve timers across bounded successful read recovery and briefly tolerate a missing pending node without repeated F.
- [x] Distinguish selection filters, range/height/corridor exclusions, temporary deferral, blocked approaches and attempt limits.
- [x] Add bounded local ground-recovery legs and short-term failed-direction memory for supported approaches.
- [x] Correct native language-label encoding and reorganize parameter controls.

Local steering recovery is not a navigation mesh, a clearance query or a guarantee of safe passage.

### Core offset maintenance

- [x] Check the five core globals, discover updates, import compatible profiles and explicitly apply changes with backup/restart.
- [x] Keep unchanged globals current even when executable-size metadata differs.
- [x] Open restricted offset repair without waiting for stale globals to initialize the SDK when exactly one readable game-window owner exists.
- [x] Keep headless SDK requirements and refuse arbitrary selection between ambiguous game windows.
- [x] Offer a separate warning/consent flow for confirmed candidates from incomplete discovery.
- [x] Repeat two-sample validation before candidate application; retain process/world identity, freshness, active-profile consistency, cancellation, update lock and atomic backup/write checks.
- [x] Record incomplete discovery honestly rather than relabeling it as a complete scan.

**Scope:** these are structural checks of five core globals and supported layouts. Undiscovered alternatives cannot be excluded after an incomplete search. Other client changes may require a new executable. No game function calls or game-memory writes are added by offset maintenance.

## 3.3-HF1 - implemented, packaged and published

- [x] Add Upper/Outer Reshanta (`Abyss_Reshanta_D`) to automatic world lookup and the PLANNER/MOBFARM map selectors.
- [x] Supply a separate 4096 x 4096 local map with independent calibration; do not reuse Lower Reshanta bounds.
- [x] Display 1,316 potential XY monster spawn locations covering 86 NPC IDs, with name/ID search. Static catalog markers do not prove live presence or known height.
- [x] Enable world-bound Upper MOBFARM zones with live-target identity, range, life-state and input-ownership checks; bypass the ground-world material catalog as on Lower.
- [x] Extend confirmed opposite-native-side Enemies (Abyss) display to Upper. This adds no automatic player combat.
- [x] Build and publish the complete Windows package and separate source archive; prepare the cumulative update with the required `assets/maps/reshanta_upper` folder.
- [ ] Verify player/spawn alignment, live Upper farming and enemy-display acceptance in game.

The full HF1 installation does not need an older 3.1 base. The cumulative update retains that base requirement and must also include the new Upper folder. No missing resource spawns or heights were invented. This hotfix does not resolve the three-second unavailable-context investigation.

## Planned functional additions - approved 2026-12-14

These items are approved roadmap work, not implemented features or a release-date commitment.

### Route queue

- [ ] Create and edit an ordered queue of saved routes, with per-entry repetition and an explicit end-of-queue action.
- [ ] Finish the current entry before starting the next; preserve each route's gathering mode, FP rules and required recorded actions.
- [ ] Validate world, route availability and a usable connection between entries. Do not invent a safe passage or silently change worlds.
- [ ] Provide queue start/pause/resume/stop controls and stop or hold on an invalid entry instead of skipping required actions blindly.

### Automatic recovery after a manual pause

- [ ] Add a configurable inactivity timeout after manual interruption; resume automatically when it expires, without asking the user to confirm each continuation.
- [ ] Restart the timeout when further manual input occurs. Resume only with game focus, released controls, valid input and the same confirmed character/world context.
- [ ] Continue the previously paused activity only when its ownership and prerequisites are still valid. For routes, rejoin the nearest admissible segment without skipping required gathering/travel events.
- [ ] An explicit Stop cancels pending automatic recovery. Death, changed context, failed input, another active controller or bag protection must not be bypassed by the timer.

### Inventory-full protection

- [ ] Read trustworthy current bag capacity/free slots and expose an enable switch with a configurable minimum-free-slot threshold.
- [ ] When the threshold is reached, finish or safely interrupt the current action, release owned input and pause gathering/farming/route work before further collection requests.
- [ ] Show the inventory-related pause reason; unknown or stale capacity must not be treated as available space.
- [ ] Keep inventory protection latched until capacity and the selected recovery policy allow continuation; a manual-pause timeout must not override it.
- [ ] Do not add automatic sale, discard or decomposition as part of this protection.

## Open investigations and live acceptance

### Priority 1 — unavailable-context stop

- [ ] Identify which world/camera/player/action read is lost in the reported three-second stop.
- [ ] Record per-component loss reasons and duration; the existing supplied report does not establish the failing component.
- [ ] Reproduce during ordinary gathering versus loading/teleport transitions before changing recovery policy.

The reported log contained repeated temporary read interruptions and one timeout stop. Startup offset repair and candidate application do **not** claim to fix that timeout.

### Priority 2 — route and FP acceptance

- [ ] Test FP-driven repeat after short/full/empty laps, unreadable FP, landing failures, pause/resume/stop and finite cycle limits.
- [ ] Verify Odyle approach from below/from the side and after recovery.
- [ ] Complete mixed map-created/manually recorded route and mid-air cancellation acceptance.
- [ ] Recheck remount after disappearance, partial gathering and recovery under combat/water restrictions.
- [ ] Compare initial and sustained F9 selection under identical filters and areas before changing selection rules.
- [ ] Exercise focus loss, manual input, process/world changes and input-backend failures.
- [ ] Regress MOBFARM, counterattack and bounded obstacle recovery in live scenarios.

### Priority 3 — offset and installation acceptance

- [ ] Test complete/incomplete discovery, import, consent cancellation, failed recheck, stale process/world/profile and restart failure in game.
- [ ] Verify settings/route preservation when updating existing 3.1/3.2/3.3 installations.
- [x] Update the [full English illustrated manual](BE-3.3-FULL-MANUAL-ILLUSTRATED-EN.pdf) for 3.3/HF1: 64 portrait pages, 34 chapters, 15 illustrated reference pages, FP-loop controls, offset check/apply/restart and Upper/Outer Reshanta.
- [x] Check all PDF pages, text encoding, table bounds and chapter links. Label retained 3.1 screenshots explicitly as reference images.
- [ ] Replace the dated reference screenshots with actual 3.3/HF1 interface captures when available; do not describe the existing illustrations as tested 3.3 screenshots.

## Distribution and offline evidence

- [x] Publish the full 3.3-HF1 GitHub release and separate source snapshot; earlier 3.3 releases remain available.
- [x] Prepare the cumulative 3.1/3.2/3.3-to-3.3-HF1 update for installations retaining the full 3.1 assets; no intermediate hotfix chain is required. Include the new Upper map folder even though unchanged base assets are omitted.
- [x] Include matching EXE/PDB, a complete standalone parameter profile, language packs and dependency notices.
- [x] Verify ZIP CRC, file hashes, EXE/PDB matching and inherited asset hashes; exclude personal settings/routes/logs/captures.
- [x] Pass 130 route-runner and 65 route-store assertions for FP-loop work, plus 36 resolver assertions and 42 width/font/status layouts for candidate application.

These are scoped offline checks, not full gameplay certification. A clean rebuild from the distributed source archive has not been recorded.

## Out of scope / no committed delivery

- Mandatory walking between every resource pair or unconditional immediate takeoff.
- A complete terrain pathfinder or guaranteed obstacle clearance.
- Underwater Cypri/fish gathering.
- Further maps beyond the four currently supported worlds; no additional map expansion is committed.
- Automatic continuation after unresolved process/world changes.
- Treating hidden/protected pages as readable or bypassing access restrictions.
