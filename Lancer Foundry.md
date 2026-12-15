# Lancer Foundry

Foundry configuration and module decisions for the Lancer trial. Record play observations in the [Lancer session log](Session%20Logs/Session%20Zero%20Part%201%20-%20Lancer.md); use [System Trials](System%20Trials.md) for the comparison and decision.

## Trial target

- **Platform:** Foundry v13.351; the export does not identify the Foundry instance.
- **Game system:** LANCER 3.1.3.
- **World ID:** `lancer`.
- **Final loadout:** GM-supplied configuration below. The active state reflects the final setup, not just the original minimal profile.

## Final world loadout

Final module configuration supplied for the running `lancer` world on Foundry v13.351 with LANCER 3.1.3.

| Module | Version | State |
| --- | --- | --- |
| CodeMirror (`_CodeMirror`) | 5.58.3-fvtt5 | Inactive |
| Advanced Drawing Tools (`advanced-drawing-tools`) | 14.0.0 | Active |
| Bar Brawl (`barbrawl`) | 1.9.0 | Active |
| The Best Token Generator (`best-token-generator`) | 1.3.1 | Inactive |
| Color Picker (`color-picker`) | 1.3 | Active |
| Carousel Combat Tracker (`combat-tracker-dock`) | 4.1.8 | Inactive |
| LANCER QoL (`csm-lancer-qol`) | 3.0.1 | Active |
| Dice Tray (`dice-calculator`) | 3.5.5 | Active |
| Dice So Nice! (`dice-so-nice`) | 5.3.4 | Active |
| Force Client Settings (`force-client-settings`) | 2.6.0 | Active |
| JB2A - Jules and Ben's Animated Assets - Free Content (`JB2A_DnD5e`) | 0.9.5 | Active |
| Annoying's Lancer Alternative Sheets (`lancer-alternative-sheets`) | 1.5.7 | Active |
| Lancer Combat Banner (LaSossis fork) (`lancer-combat-banner`) | 2.0.5 | Active |
| Lancer Ruler Integration (`lancer-speed-provider`) | 7.3 | Active |
| Lancer Weapon FX (`lancer-weapon-fx`) | 2.3.1 | Active |
| libWrapper (`lib-wrapper`) | 1.13.5.1 | Active |
| Quick Insert - Search Widget (`quick-insert`) | 3.8.0 | Active |
| Sequencer (`sequencer`) | 4.3.2 | Active |
| socketlib (`socketlib`) | v1.1.4 | Active |
| Token Action HUD Core (`token-action-hud-core`) | 2.1.2 | Active |
| Token Action HUD LANCER (`token-action-hud-lancer`) | 1.3.0 | Active |
| Token Tooltip Alt (`token-tooltip-alt`) | 3.4.0 | Inactive |
| Token Magic FX (`tokenmagic`) | 0.7.6.3 | Active |
| Zoom/Pan Options (`zoom-pan-options`) | 2.1.2 | Active |
| **Foundry VTT** | **13.351** | **Platform** |
| **LANCER system** | **3.1.3** | **System** |

The original minimal trial baseline was the LANCER system, Dice Tray, Force Client Settings, Quick Insert, and LANCER QoL. The final loadout also includes additional active modules; use this full configuration as the VTT setup being evaluated.

## Settings snapshot

Captured from the GM's browser at `2026-12-15T01:33:23Z`. World settings apply across the world; user and client settings reflect only that browser and account. The export included registered settings shown in the settings UI.

| Scope | Setting | Captured value | Default |
| --- | --- | --- | --- |
| World | Dice So Nice: Animate roll tables | `true` | `false` |
| World | Dice So Nice: Immediately display chat messages | `true` | `false` |
| World | Dice So Nice: Hide 3D dice on secret rolls | `true` | `true` |
| World | Dice So Nice: Show ghost dice | `"0"` | `false` |
| User | Lancer Ruler Integration: Standard color | `#1e88e5` | `#1e88e5` |
| User | Lancer Ruler Integration: Boost color | `#ffc107` | `#ffc107` |
| User | Lancer Ruler Integration: Over-boost color | `#d81b60` | `#d81b60` |
| Client | Zoom/Pan Options: Pan/zoom mode | `Touchpad` | `Mouse` |

The follow-up capture supplied the 3D secret-roll and ruler-color values. The `showGhostDice` value remains ambiguous because it was exported as a string although its default is boolean; confirm its meaning before treating it as a deliberate override.

## Setup notes

- LANCER Automations and Wall Height remain outside the first pass. Add them only if a specific trial question calls for them.
- The final loadout is broader than the original minimal baseline. Note module-related friction during play so it is not attributed to LANCER or Foundry alone.
- The Foundry v13 recommendations guide is preference-driven and describes overlapping UI, automation, and effects modules; do not copy its full profile wholesale.

## Before play

- Confirm this configuration loads cleanly on the target server and check package compatibility. In particular, verify Advanced Drawing Tools 14.0.0 with Foundry v13.351.
- Load only core data needed by the selected pilots. Keep non-core LCPs out of the first pass.
- Give each player ownership of their live actor. Check the pilot, mech, permissions, and a representative weapon or system from a player account.
- If the final module configuration changes, update the loadout snapshot. Test any further changes one at a time.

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
