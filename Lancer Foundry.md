# Lancer Foundry

Foundry configuration and module decisions for the Lancer trial. Record play observations in [System Trials](System%20Trials.md), not here.

## Trial target

- **Server:** Foundry v13, Foundry 2. Exact build still needs confirmation.
- **Game system:** LANCER 3.1.3 is the researched target. Confirm the installed version and that data for the selected pilots is loaded before play.
- **World:** Use a clearly named trial world, separate from campaign worlds.
- **Current status:** Foundry 2 has not yet been accessed. No Lancer module installation or activation is confirmed.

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
| Bar Brawl, Lancer Weapon FX, Token Action HUD, Carousel, Token Tooltip Alt, Lancer QoL, Ownership Viewer | Not selected | These remain optional candidates, not part of the agreed baseline. Add only if a concrete need justifies expanding the setup. Carousel would be an alternative tracker, not an additional tracker. |

The requested first-pass baseline is the LANCER system plus Dice Tray, Force Client Settings, and Quick Insert. The Foundry v13 recommendations guide is preference-driven and describes overlapping UI, automation, and effects modules; do not copy its full profile.

## Before play

- Confirm the server's exact Foundry build, system version, and package compatibility.
- Check whether Dice So Nice is already present before installing another copy.
- Load only core data needed by the selected pilots. Keep non-core LCPs out of the first pass.
- Give each player ownership of their live actor. Check the pilot, mech, permissions, and a representative weapon or system from a player account.
- Record any additional module decision here before adding it. Test one change at a time.

## Research references

- Helpful videos: [YouTube video 1](https://www.youtube.com/watch?v=4vKcq_7qyX8) and [YouTube video 2](https://www.youtube.com/watch?v=6-7Ixjcj7gg).
- Map-making tools already owned: [Hex Kit](https://cone.itch.io/hex-kit) and [Dungeondraft](https://dungeondraft.net/).
- [Lancer Foundry recommendations](https://docs.google.com/document/d/1LMheBJ9F1FDio65x257kQ2WCsqk-oZpae7qhPCbzNak/edit), a July 2026 v13 guide shaped by its author's preferences.
- [Lancer baseline Reddit thread](https://www.reddit.com/r/LancerRPG/comments/1yhvbjj/current_bestpractices_foundry_baseline/). Its author's installed packages are not evidence of this trial server's installed packages.
- [LANCER](https://foundryvtt.com/packages/lancer), [Dice So Nice](https://foundryvtt.com/packages/dice-so-nice), [Dice Tray](https://foundryvtt.com/packages/dice-calculator), [Force Client Settings](https://foundryvtt.com/packages/force-client-settings), [Quick Insert](https://foundryvtt.com/packages/quick-insert), [Bar Brawl](https://foundryvtt.com/packages/barbrawl), [Lancer Weapon FX](https://foundryvtt.com/packages/lancer-weapon-fx), [Token Action HUD LANCER](https://foundryvtt.com/packages/token-action-hud-lancer), [Carousel Combat Tracker](https://foundryvtt.com/packages/combat-tracker-dock), [Token Tooltip Alt](https://foundryvtt.com/packages/token-tooltip-alt), [Lancer QoL](https://foundryvtt.com/packages/csm-lancer-qol), and [Ownership Viewer](https://foundryvtt.com/packages/permission_viewer).
