# Draw Steel Foundry

Foundry configuration and module decisions for the Draw Steel trial. Record play observations in the [Draw Steel session log](Session%20Logs/Session%20Zero%20Part%202%20-%20Draw%20Steel.md); use [System Trials](System%20Trials.md) for the comparison and decision.

## Trial target

- **Server:** Foundry v14 Build 371.
- **Game system:** Draw Steel 1.2.4.
- **World ID:** `draw-steel`.
- **Verified loadout:** See the snapshot below. This records the actual enabled state, which may differ from the intended profile.

## Verified world loadout

Captured from the running `draw-steel` world on Foundry v14.371 with Draw Steel 1.2.4.

| Module | Version | State |
| --- | --- | --- |
| The Best Token Generator (`best-token-generator`) | 1.3.1 | Active |
| Color Picker (`color-picker`) | 1.8 | Active |
| Dice Tray (`dice-calculator`) | 4.0.7 | Active |
| Dice So Nice! (`dice-so-nice`) | 6.4.6 | Active |
| Draw Steel - Ability HUD (`draw-steel-ability-hud`) | 1.0.12 | Active |
| Draw Steel: Battle Log (`draw-steel-battle-log`) | 2.1.2 | Active |
| Draw Steel: Combat Tools (`draw-steel-combat-tools`) | 2.2.7.1 | Active |
| Draw Steel - Combat Tracker (`draw-steel-combat-tracker`) | 1.0.9 | Active |
| Draw Steel: CTLib (`draw-steel-ctlib`) | 2.1.4 | Active |
| Draw Steel - Encounter Builder (`draw-steel-encounter-builder`) | 1.0.2 | Active |
| Draw Steel Plus (`draw-steel-plus`) | 2.4.0 | Inactive |
| Draw Steel - Resources UI (`draw-steel-resources-ui`) | 1.0.8 | Active |
| Draw Steel Rolls (`draw-steel-rolls`) | 1.5.5 | Inactive |
| Draw Steel: Token Override (`ds-token-override`) | 0.3.1 | Active |
| Force Client Settings (`force-client-settings`) | 2.6.0 | Active |
| Forge to Steel Importer (`forge-to-steel-importer`) | 0.1.0 | Active |
| libWrapper (`lib-wrapper`) | 1.13.5.1 | Active |
| Moulinette Media Search (`moulinette`) | 14.1.0 | Active |
| Quick Insert - Search Widget (`quick-insert`) | 3.8.0 | Active |
| socketlib (`socketlib`) | v1.1.4 | Active |
| Zoom/Pan Options (`zoom-pan-options`) | 2.2.1 | Active |
| **Foundry VTT** | **14.371** | **Platform** |
| **Draw Steel system** | **1.2.4** | **System** |

The intended profile and notes below are recommendations; this snapshot is the observed world state.

## Module decisions

| Package | Trial decision | Version / state |
| --- | --- | --- |
| Draw Steel system | Required | 1.2.4, verified on this server. |
| Dice So Nice | Keep | 6.4.6 was already installed and active. |
| Dice Tray | Include | 4.0.7 installed; confirm enabled. |
| Force Client Settings | Include | 2.6.0 installed; verify it on v14 before relying on it, and force only preferences needed for play. |
| Quick Insert - Search Widget | Include | 3.8.0 installed; confirm enabled. |
| Draw Steel: Combat Tools | Include | 2.2.7.1 installed. Enable required dependencies only; leave optional dependencies unselected. Test it with Draw Steel Plus before play. |
| Draw Steel: CTLib | Required dependency | 2.1.4 installed for Combat Tools. |
| Socketlib, Color Picker, libWrapper | Required dependencies | Enable only as required by Combat Tools. libWrapper was already active; confirm the other required dependencies in Module Management. |
| Draw Steel: Ability HUD | Include | 1.0.12 installed; confirm enabled and test the official package on the server build. |
| Draw Steel Plus | Include | 2.4.0 installed; confirm enabled. Test its sheets and messages with Combat Tools. |
| Draw Steel: Combat Tracker | Exclude | The available package is v13-only. Use the system's core tracker. |
| Wall Height | Exclude | Do not install. Add ordinary Foundry walls only if Draw Steel needs them for collision handling. |
| Hideout, Encounter Builder, Battle Log, Token Override, Resources UI, Global Progress Clocks | Not selected | Optional candidates for a later pass if their features answer a specific need. Resources UI's listed package compatibility was v13, not v14. Token Override also changes tracker presentation. |

The system maintainer describes Draw Steel as usable on its own. The first-pass profile adds the requested shared utilities, Combat Tools, Ability HUD, and Draw Steel Plus without taking every community-recommended module.

## Installed before this profile

Other modules recorded as already active: Draw Steel Combat Tracker 1.0.9, libWrapper, Moulinette Media Search, and Zoom/Pan Options. Dice So Nice is listed above. Draw Steel Combat Tracker is not part of the trial profile; verify its compatibility and disable it if it conflicts with the core tracker or the selected modules.

## Before play

- Confirm the selected modules are saved and enabled in the `Draw Steel!` world. The last recorded activation dialog state was not confirmed saved.
- Verify Combat Tools' required dependencies. Keep its optional dependencies off.
- With Combat Tools and Draw Steel Plus together, check the actor sheet, chat messages, ability rolls, and automated effects. Reports about compatibility conflict; documentation says they work together, but newer features may not be styled for Draw Steel Plus sheets and messages.
- Test with a player account: open the sheet, make a typical action, spend a resource, change a condition or damage value, and confirm the GM sees the result.
- Keep these packages and versions here current if the profile changes.

## Research references

- [Draw Steel configuration Reddit thread](https://www.reddit.com/r/drawsteel/comments/1yhv7c9/foundry_configuration_recommendations/). Recommendations are options, not a required bundle.
- [Draw Steel system](https://foundryvtt.com/packages/draw-steel), [Dice So Nice](https://foundryvtt.com/packages/dice-so-nice), [Dice Tray](https://foundryvtt.com/packages/dice-calculator), [Force Client Settings](https://foundryvtt.com/packages/force-client-settings), [Quick Insert](https://foundryvtt.com/packages/quick-insert), [Combat Tools](https://foundryvtt.com/packages/draw-steel-combat-tools), [CTLib](https://foundryvtt.com/packages/draw-steel-ctlib), [Ability HUD](https://foundryvtt.com/packages/draw-steel-ability-hud), [Draw Steel Plus](https://foundryvtt.com/packages/draw-steel-plus), [Hideout](https://foundryvtt.com/packages/draw-steel-hideout), [Encounter Builder](https://foundryvtt.com/packages/draw-steel-encounter-builder), [Battle Log](https://foundryvtt.com/packages/draw-steel-battle-log), [Resources UI](https://foundryvtt.com/packages/draw-steel-resources-ui), [Token Override](https://foundryvtt.com/packages/ds-token-override), [Global Progress Clocks](https://foundryvtt.com/packages/global-progress-clocks), and [Draw Steel: Combat Tracker](https://foundryvtt.com/packages/draw-steel-combat-tracker).
