# Lancer Foundry

Foundry configuration and module decisions for the Lancer trial. Record play observations in the [Lancer session log](Session%20Logs/Session%20Zero%20Part%201%20-%20Lancer.md); use [System Trials](System%20Trials.md) for the comparison and decision.

## Trial target

- **Observed platform:** Foundry v13.351; the export does not identify the Foundry instance.
- **Game system:** LANCER 3.1.3.
- **World ID:** `lancer`.
- **Verified loadout:** See the snapshot below. This records the actual enabled state, which may differ from the intended profile.

## Verified world loadout

Captured from the running `lancer` world on Foundry v13.351 with LANCER 3.1.3. All listed modules were active.

| Module | Version | State |
| --- | --- | --- |
| CodeMirror (`_CodeMirror`) | 5.58.3-fvtt5 | Active |
| Bar Brawl (`barbrawl`) | 1.9.0 | Active |
| The Best Token Generator (`best-token-generator`) | 1.3.1 | Active |
| Carousel Combat Tracker (`combat-tracker-dock`) | 4.1.8 | Active |
| Dice Tray (`dice-calculator`) | 3.5.5 | Active |
| Dice So Nice! (`dice-so-nice`) | 5.3.4 | Active |
| Force Client Settings (`force-client-settings`) | 2.6.0 | Active |
| JB2A - Jules and Ben's Animated Assets - Free Content (`JB2A_DnD5e`) | 0.9.5 | Active |
| Lancer Weapon FX (`lancer-weapon-fx`) | 2.3.1 | Active |
| libWrapper (`lib-wrapper`) | 1.13.5.1 | Active |
| Quick Insert - Search Widget (`quick-insert`) | 3.8.0 | Active |
| Sequencer (`sequencer`) | 4.3.2 | Active |
| socketlib (`socketlib`) | v1.1.4 | Active |
| Token Action HUD Core (`token-action-hud-core`) | 2.1.2 | Active |
| Token Action HUD LANCER (`token-action-hud-lancer`) | 1.3.0 | Active |
| Token Tooltip Alt (`token-tooltip-alt`) | 3.4.0 | Active |
| Zoom/Pan Options (`zoom-pan-options`) | 2.1.2 | Active |
| **Foundry VTT** | **13.351** | **Platform** |
| **LANCER system** | **3.1.3** | **System** |

The decisions below describe the intended trial profile; the snapshot above records the observed world state.

## Module decisions

| Package | Trial decision | Notes |
| --- | --- | --- |
| LANCER system | Required | Target version 3.1.3; verify on the server. |
| Dice So Nice | Recheck | A Reddit post reports it was already installed in that author's setup. That does not confirm its status on Foundry 2; use a v13-compatible release if wanted. |
| Dice Tray | Include | Version 3.5.5 was verified for v13. |
| Force Client Settings | Include | Version 2.6.0 supports Foundry 10+ and was verified for v13. Force only preferences needed for play. |
| Quick Insert - Search Widget | Include | Version 3.8.0 supports Foundry 13.341+ and was verified for 14.369. |
| Wall Height | Exclude | Not part of either trial profile. |
| Lancer Automations | Exclude from first pass | Complex setup may add house rules or third-party content. Reconsider only if automation becomes a specific trial question. |
| Token Tooltip Alt | Exclude | Decided not to use it in the trial. |
| Lancer QoL | Include | Decided to enable it for the trial. |
| Bar Brawl, Lancer Weapon FX, Token Action HUD, Carousel, Ownership Viewer | Not selected | Optional candidates, not part of the agreed baseline. Add only if a concrete need justifies expanding the setup. Carousel would be an alternative tracker, not an additional tracker. |

The requested first-pass setup is the LANCER system plus Dice Tray, Force Client Settings, Quick Insert, and Lancer QoL. The Foundry v13 recommendations guide is preference-driven and describes overlapping UI, automation, and effects modules; do not copy its full profile.

## Before play

- Confirm the server's exact Foundry build, system version, and package compatibility.
- Check whether Dice So Nice is already present before installing another copy.
- Load only core data needed by the selected pilots. Keep non-core LCPs out of the first pass.
- Give each player ownership of their live actor. Check the pilot, mech, permissions, and a representative weapon or system from a player account.
- Record any additional module decision here before adding it. Test one change at a time.

## Possible campaign tools

- [LANCER GM resources index](https://docs.google.com/document/d/1JHaitUPveU3Nfh5vKsN8VorlNEk1kRUyEsEAo9xauFc/edit?tab=t.0): user-shared master list; contents not reviewed here.
- [Lancer maps and tokens](https://drive.google.com/drive/folders/1zw2UoA3dA_bFH2AbK0c1rhtd7VLLnQFs): user-shared asset folder; contents not reviewed here.
- NPC deployable LCP references: [Discord post 1](https://discord.com/channels/426286410496999425/760966283545673730/790425413646155787) and [Discord post 2](https://discord.com/channels/426286410496999425/760966283545673730/1330383134101078139). User-shared; contents not reviewed here.
- [Lancer map-creation tool](https://interpoint-station.itch.io/lancer-map-creation-tool)
- [Map collection](https://docs.google.com/spreadsheets/d/1HEcgdjk2klCRLdrJU4wdXFnuscDnXuH43J9OcTKkKE8/edit?gid=1662249392#gid=1662249392)
- [Retrograde](https://www.retrogrademinis.com/): consider level 2 miniatures.

## Research references

- Helpful videos: [YouTube video 1](https://www.youtube.com/watch?v=4vKcq_7qyX8) and [YouTube video 2](https://www.youtube.com/watch?v=6-7Ixjcj7gg).
- Map-making tools already owned: [Hex Kit](https://cone.itch.io/hex-kit) and [Dungeondraft](https://dungeondraft.net/).
- [Lancer Foundry recommendations](https://docs.google.com/document/d/1LMheBJ9F1FDio65x257kQ2WCsqk-oZpae7qhPCbzNak/edit), a July 2026 v13 guide shaped by its author's preferences.
- [Lancer baseline Reddit thread](https://www.reddit.com/r/LancerRPG/comments/1yhvbjj/current_bestpractices_foundry_baseline/). Its author's installed packages are not evidence of this trial server's installed packages.
- [LANCER](https://foundryvtt.com/packages/lancer), [Dice So Nice](https://foundryvtt.com/packages/dice-so-nice), [Dice Tray](https://foundryvtt.com/packages/dice-calculator), [Force Client Settings](https://foundryvtt.com/packages/force-client-settings), [Quick Insert](https://foundryvtt.com/packages/quick-insert), [Bar Brawl](https://foundryvtt.com/packages/barbrawl), [Lancer Weapon FX](https://foundryvtt.com/packages/lancer-weapon-fx), [Token Action HUD LANCER](https://foundryvtt.com/packages/token-action-hud-lancer), [Carousel Combat Tracker](https://foundryvtt.com/packages/combat-tracker-dock), [Token Tooltip Alt](https://foundryvtt.com/packages/token-tooltip-alt), [Lancer QoL](https://foundryvtt.com/packages/csm-lancer-qol), and [Ownership Viewer](https://foundryvtt.com/packages/permission_viewer).
