# BE — AION 2 ESP & Automation

**External ESP, automatic resource gathering, route playback and MOBFARM for AION 2 Global Steam.**

BE combines an ESP overlay, local world maps and input automation in one Windows application. It reads game information externally, displays supported objects, gathers selected resources, follows routes and farms eligible monsters inside a configured area.

[Downloads](https://github.com/no-square/a2eg/releases) · [3.3-HF1](https://github.com/no-square/a2eg/releases/tag/v3.3-HF1) · [Source code](https://github.com/no-square/a2eg/releases/tag/v3.3-HF1_sc) · [Roadmap](3_2_ROADMAP.md)

## ESP overlay

Configure object categories, boxes, labels, colours, distances, snaplines, off-screen arrows and target information.

**Enemies (Abyss)** displays players with a confirmed opposite native side in Lower and Upper Reshanta. Unknown or inconsistent identity data is excluded. This is a visual filter, not automatic player combat.

ESP visibility, map layers and gathering filters are independent settings.

## Automatic gathering

**F9 AutoGathering** searches for permitted live resources within 200 metres, approaches them and sends the collection input. Resource filters, optional gathering areas and allowed-location restrictions control which nodes are eligible.

Odyle gathering includes flight handling, close interaction approach, low-FP landing and recovery. Minimum takeoff FP and Resume FP are separate conditions. If no next eligible node is found within the bounded search window, the controller requests landing rather than hovering indefinitely.

A resource that disappears during approach can be deferred without stopping the entire session. Optional counterattack during gathering depends on confirmed live threat data.

## Route recording and playback

Create routes on the map or record movement through the world. Review points and supported travel events, organize routes in a library, and import/export individual routes or collections as `.a2routes` files.

- **Fixed Gather Points:** follow explicit resource stops and collect when a matching live node is available.
- **Gather Along Route:** gather selected live ground resources and Odyle within a forward corridor, then rejoin the route without skipping required recorded actions.
- **Flight events:** replay supported takeoff, mid-air cancellation, falling and touchdown transitions.
- **Loops:** repeat a chosen number of laps or continue indefinitely.
- **FP-based restart:** land, confirm stable Ground and wait for the configured FP percentage before the next lap. Empty laps retain a cooldown.

Recorded paths preserve measured coordinates. Map-created waypoints with unknown height are not assigned invented terrain information. Local obstacle recovery is bounded; a drawn route is not a verified collision-free passage.

## MOBFARM

Automatically select and attack eligible live monsters inside a fixed farming area, with configurable melee/ranged approach distances and material-based filtering where supported.

The controller confirms target identity before attacking, controls LMB/RMB input and sends periodic loot-interaction requests. Sending an interaction does not prove successful pickup.

Lower and Upper Reshanta use the Abyss live-monster policy without requiring entries in the ground-world material catalog.

Gathering, route playback and MOBFARM operate as separate modes and do not run concurrently.

## Local maps and spawn locations

Supported maps in **3.3-HF1**:

- Verteron
- Altgard
- Chaotic Lower Reshanta
- Chaotic Upper / Outer Reshanta — `Abyss_Reshanta_D`

Maps provide live player position and heading, supported static resource catalogs, route editing and farming-area placement. Lower and Upper Reshanta also have monster spawn layers with name/NPC-ID search.

Upper Reshanta includes **1,316 potential spawn points covering 86 NPC IDs**. Static markers indicate known locations, not confirmed live mobs or guaranteed current presence. MOBFARM still requires an eligible live target.

Map images and supplied catalogs are stored locally.

## Built-in offset maintenance

Client updates can invalidate memory addresses. **CONFIG → Client parameters** provides:

- Checking the five current core globals.
- Searching for updated candidates.
- Importing a complete compatible profile.
- Explicit application with a `.bak` backup and restart.
- A separate warning and fresh recheck before applying confirmed candidates from an incomplete search.
- Diagnostic report export.

When outdated globals prevent SDK initialization, the restricted parameter menu can open for one unambiguous readable game-window owner.

Incomplete discovery remains labeled incomplete: undiscovered alternatives cannot be excluded. Five valid core globals do not establish compatibility of every internal field; some patches require a new executable.

## Interface and controls

English, Spanish, Brazilian Portuguese, German, French, Japanese and Korean language packs are included, with English fallback.

| Shortcut | Action |
| --- | --- |
| Ctrl+Insert | Open/close the menu |
| F9 | Start/stop nearby gathering, or pause/resume an existing route |
| F10 | Start/pause/resume route recording |
| Ctrl+F10 | Finish and save recording |
| Alt+E | Start/pause/resume MOBFARM |

Use **Stop route** before starting independent nearby gathering.

## Installation

1. Download the **full Windows x64 package** for a new installation.
2. Extract the entire archive into a writable folder, preserving its directory structure.
3. Install the supplied FakerInput driver if needed; restart Windows if prompted.
4. Use AION 2 control mode and leave in-game auto-walk off.
5. Launch `aion_external_v3.3-HF1.exe`, elevated if required for process access.
6. Check the parameter profile and begin with a short supervised test. Keep the game focused for input automation.

**Cumulative updates require the base assets specified in their instructions.** HF1 updates include the new `assets/maps/reshanta_upper` folder; retain the existing base assets too.

Back up settings, routes and offsets before updating. New route saves use **schema 8**, which older executables cannot read.

## Known limitations and reporting

- No complete terrain pathfinder or guaranteed obstacle clearance.
- Underwater Cypri/fish gathering is not implemented.
- The three-second world/camera/player availability stop remains under investigation.
- Full live acceptance of new FP-loop, offset-maintenance and Upper-map scenarios remains pending.

For bug reports, include the version, world, operating mode, exact status/error and relevant settings. Attach `gather_input.log`, the route for playback issues or the exported report for offset issues. Remove private information before posting logs publicly.

BE reads process memory externally and generates input separately. It does not inject a module into the game or install game hooks. There is no guarantee of being undetected or account-safe.
