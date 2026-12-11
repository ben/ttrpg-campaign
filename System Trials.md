# System Trials

> Planning note for trying Lancer and Draw Steel. No system has been selected, and no trial play has happened yet. Keep observations from actual play separate from this plan.

## Trial brief

- **Group:** GM plus four players.
- **Time:** One two-hour trial is scheduled; a second session is possible if the first is inconclusive.
- **Foundry:** Draw Steel runs on Foundry v14. Lancer runs on Foundry v13.
- **Player tools:** Use Forge Steel and COMP/CON for character planning. Foundry is the live copy during play.
- **Content:** No paid content is planned. The GM has access to the PDFs for reference; do not copy sourcebook text into this note.
- **Decision goal:** Evaluate the whole experience, including genre, rules, character creation, Foundry, preparation, and the extra player tools. Fantasy is currently more familiar to the group, so give Lancer a deliberate, comparable test.

## Research snapshot

Checked 11 December 2026. Version and module details may change before play.

| Area | Finding | Trial implication |
| --- | --- | --- |
| Lancer in Foundry | Lancer 3.1.3 is verified for Foundry v13. It supports Comp/Con imports, LCP data, and automation for calculations and attacks. Some automation flows remain incomplete. | Test the exact actions the group needs, including attack setup, damage, heat, and status tracking. Do not assume every rule resolves automatically. |
| Draw Steel in Foundry | Draw Steel 1.2.4 is verified for Foundry v14. It has native hero sheets and combat features, including its initiative and combatant-group handling. | Test the system as installed on the v14 server. |
| Forge Steel | Forge Steel supports hero creation and play, tracks resources and conditions, and can export hero sheets. A community Foundry importer accepts Forge Steel `.ds-hero` files, but requires manual installation and only supports classes available in the Foundry system compendiums. | Try the importer with a representative build before the session. If the class is unsupported or the import is unreliable, record that and prepare a Foundry copy without making the live trial depend on it. |
| Free Draw Steel content | *Road to Broadhurst* is a free Foundry adventure for three to six first-level heroes, with pregenerated heroes and prepared scenes. | Optional low-prep reference. Using it tests a prepared adventure, not a directly comparable home-built scenario. |

Sources: [Lancer Foundry system](https://foundryvtt.com/packages/lancer), [Lancer setup FAQ](https://github.com/Eranziel/foundryvtt-lancer/wiki/FAQ), [Lancer feature notes](https://github.com/Eranziel/foundryvtt-lancer/wiki/Tutorial-and-Features), [Comp/Con import guide](https://github.com/Eranziel/foundryvtt-lancer/wiki/Importing-Pilots-from-Comp-Con), [Draw Steel Foundry system](https://foundryvtt.com/packages/draw-steel), [Forge Steel](https://forgesteel.net/), [Forge to Steel importer](https://github.com/kenpoh01/forge-to-steel-importer), [Road to Broadhurst](https://foundryvtt.com/packages/draw-steel-road-to-broadhurst).

## Player preparation

Ask each player to try both character tools before the session and note how long setup takes, what choices were engaging or confusing, and what they needed to look up.

| System | Build and transfer | Before play |
| --- | --- | --- |
| Lancer | Build a core-content pilot in COMP/CON, then export or share it for import into the Lancer Foundry world. | Check the pilot, mech, permissions, and a representative weapon or system. Keep non-core LCPs out of the first pass. |
| Draw Steel | Build a first-level hero in Forge Steel and save the `.ds-hero` export or a PDF as a fallback. | Test the community importer for the chosen class. Check the Foundry actor against Forge Steel. Treat any differences or manual re-entry as part of the evaluation. |

For both games, Foundry is authoritative during the session. Treat edits in COMP/CON or Forge Steel as planning changes, then test a deliberate re-import between sessions. Check what it changes before relying on re-imports; do not assume there is live synchronization.

## Foundry preparation

1. Use the existing separate v13 and v14 servers. Make a clearly named trial world for each so the test does not alter a campaign world.
2. Record the Foundry, game-system, and enabled-module versions. Keep each world close to its normal setup, but avoid installing a large module bundle just for the first pass.
3. Give each player ownership of their live actor. Pre-import or prepare the actors, one or two enemy types, and a simple scene before the session so setup does not consume play time.
4. Use core/free content. For Lancer, install only the core data needed by the selected builds. For Draw Steel, use content available without paid modules; keep the PDFs as the GM's reference.
5. Test the player workflow from a player account: open the sheet, make a typical action, spend a resource, change a condition or damage value, and confirm the GM can see the result.

### Lancer modules to consider

The supplied [Lancer Foundry recommendations](https://docs.google.com/document/d/1LMheBJ9F1FDio65x257kQ2WCsqk-oZpae7qhPCbzNak/edit) are a July 2026, Foundry v13 guide shaped by its author's preferences. It describes several overlapping UI, automation, and effects modules, not a required baseline. Do not import its full module profile for a short trial.

Start with the Lancer system and the modules already known to work on the server. For a richer player UI, test one sheet module and one action HUD. Keep the stock tracker for the baseline; treat Carousel as an optional alternative to test separately, not an extra tracker to stack on top. The guide presents Lancer Automations as a separate, complex setup that may include house rules and third-party content. Leave it out of the first comparison; consider it later only if its automation is important to the group.

## Module checklist

This is a proposed first-test profile, not a claim that the modules are installed. Check the current module list and compatibility badges on each server before the session. Foundry v13 and v14 need different compatible releases of some modules.

### Lancer on Foundry v13

The Lancer Reddit post says Dice So Nice and Bar Brawl are already installed. In comments checked 11 December 2026, one person recommended starting with the supplied guide; later replies suggested Lancer QoL and Ownership Viewer. Another mentioned Wall Height, which is outside this trial. Ownership Viewer is a general GM aid, not a Lancer requirement. This list combines the post, its comments, the supplied v13 guide, and current package compatibility information.

- [ ] **LANCER system**. Confirm version 3.1.3 and that the core data needed by the selected pilots is loaded.
- [ ] **Dice So Nice**. Enable a release compatible with Foundry v13. Check the package's current compatibility listing before play.
- [ ] **Dice Tray**. Use version 3.5.5, verified for Foundry v13. It adds a dice tray to the chat interface.
- [ ] **Force Client Settings**. Version 2.6.0 supports Foundry 10+ and is verified for v13. Use it to set only the client preferences needed for play. Its v14 compatibility is unverified.
- [ ] **Quick Insert - Search Widget**. Use version 3.8.0, which supports Foundry 13.341+ and is verified for 14.369. It provides keyboard search for actors, items, scenes, macros, and other content.
- [ ] **Bar Brawl**. Enable a v13-compatible release and configure the bars the players need, at minimum mech HP and heat. Version 1.9.0 is listed for Foundry 13.341 to 13 and verified on 13.351. Do not use the current v14-only 1.9.4 on the Lancer server.
- [ ] **Lancer Weapon FX**. Include in the first-pass experience for weapon and some tech-attack effects. Version 2.3.1 is verified for Foundry 13.351. Requires Sequencer, Socketlib, and JB2A Free or paid; enable these dependencies too. Check performance with the group before play.
- [ ] **[Token Action HUD Core](https://github.com/Larkinabout/fvtt-token-action-hud-core) and [Token Action HUD LANCER](https://github.com/tw-blob/fvtt-token-action-hud-lancer/)**. Optional action menu for common pilot and mech actions. Test it with a player account.
- [ ] **Carousel Combat Tracker**. Optional alternative tracker presentation. Use version 4.1.8, verified for Foundry v13; newer 5.x releases are v14-only. Try it without adding another tracker module.
- [ ] **Token Tooltip Alt**. Optional customizable token tooltip. Version 3.4.0 is verified for Foundry v13.

Leave **Lancer Automations** and overlapping automation stacks out of the first pass. The supplied guide warns that Lancer Automations is complex and can add house rules or third-party content. Check each module's compatibility against the server's exact Foundry v13 build before play.

**Lancer QoL** is another optional suggestion from the thread. Version 3.0.1 is verified for Foundry 13.351 and adds small conveniences such as condition effects, reaction reminders, and wreck images. **[Ownership Viewer](https://foundryvtt.com/packages/permission_viewer)** is a system-agnostic GM aid. Add either only if its features address a need during the trial.

### Draw Steel on Foundry v14

The Draw Steel system maintainer says the system is designed to run on its own. Comments checked 11 December 2026 add recommendations for Combat Tools, Hideout, Encounter Builder, Battle Log, Resources UI, Token Override, and Ability HUD. One commenter no longer uses Draw Steel Plus but still likes its negotiation and montage trackers, using Global Progress Clocks for montages instead. Another says the base system works as-is and points to the official store for art and adventures. Treat these as options, not a bundle.

- [ ] **Draw Steel system**. Confirm version 1.2.4 and test its core rolls and combat tracker alongside the Draw Steel Plus sheets.
- [ ] **Dice So Nice**. The thread author already uses it. Enable a release compatible with Foundry v14 and check that system rolls display as expected.
- [ ] **Dice Tray**. Use version 4.0.7, verified for Foundry v14. It adds a dice tray to the chat interface.
- [ ] **Force Client Settings**. Version 2.6.0 supports Foundry 10+ but is verified only for v13. Test it on v14 before the trial, and force only settings needed for play.
- [ ] **Quick Insert - Search Widget**. Version 3.8.0 supports Foundry 13.341+ and is verified for 14.369. It provides keyboard search for actors, items, scenes, macros, and other content.
- [ ] **Draw Steel: Combat Tools**. Recommended for the tactical test. Version 2.2.7.1 is verified for Foundry v14 and supports selectively enabled automation for forced movement, conditions, cover, and abilities. It requires **Socketlib**, **Color Picker**, **libWrapper**, and **Draw Steel: CTLib**; Foundry offers these dependencies during installation. Preflight the module with the five-user group and watch performance.
- [ ] **Draw Steel: Ability HUD**. Optional player-facing action menu. Version 1.0.12 is verified for Foundry 14.360. One commenter reported needing a community fork, so test the official package on the server's exact build before the trial.
- [ ] **Draw Steel Plus**. Optional alternative sheets and negotiation/montage interfaces. Version 2.4.0 is verified for Foundry 14.364+. The package discloses AI-assisted coding; check the server's exact build.

Preflight **Draw Steel Plus** with Combat Tools enabled if testing both. The thread has conflicting reports: one user saw a compatibility warning, another had no issues, and a later reply advised against installing every Combat Tools-connected module with Draw Steel Plus. Combat Tools' documentation says the modules work together, but newer features are not all styled for Draw Steel Plus sheets and messages. This is a caveat, not a confirmed hard conflict. Check the actor sheet, chat messages, ability rolls, and automated effects; record versions and warnings.

**Draw Steel: Hideout** is a reasonable optional addition if the test includes downtime. **Encounter Builder** is prep-only and depends on loaded monster compendia. **Draw Steel: Battle Log** (version 2.1.2, verified for v14) makes combat chat more compact. **Draw Steel: Token Override** (version 0.2.5, verified for v14) adds token overlays and a modified combat tracker, so test for overlap with core tracking and Combat Tools. **Draw Steel: Resources UI** was recommended for resource tracking, but its current package is verified for v13.351, not v14. **Global Progress Clocks** is a system-agnostic option for montage tracking and can track montages without Draw Steel Plus. One commenter also mentioned a Discord macro for converting maps drawn on a five-foot grid to Draw Steel's square scale. Add ordinary Foundry walls only if needed for Draw Steel collision handling; no wall-height module is planned. **Draw Steel: Combat Tracker** is listed for v13.351, not v14; the core system already provides combat tracking. Recheck these before a second session if their features matter to the group.

Reddit threads: [Lancer baseline](https://www.reddit.com/r/LancerRPG/comments/1yhvbjj/current_bestpractices_foundry_baseline/), [Draw Steel configuration](https://www.reddit.com/r/drawsteel/comments/1yhv7c9/foundry_configuration_recommendations/). Package references: [Lancer](https://foundryvtt.com/packages/lancer), [Dice So Nice](https://foundryvtt.com/packages/dice-so-nice), [Dice Tray](https://foundryvtt.com/packages/dice-calculator), [Force Client Settings](https://foundryvtt.com/packages/force-client-settings), [Quick Insert - Search Widget](https://foundryvtt.com/packages/quick-insert), [Bar Brawl](https://foundryvtt.com/packages/barbrawl), [Lancer QoL](https://foundryvtt.com/packages/csm-lancer-qol), [Ownership Viewer](https://foundryvtt.com/packages/permission_viewer), [Carousel Combat Tracker](https://foundryvtt.com/packages/combat-tracker-dock), [Token Tooltip Alt](https://foundryvtt.com/packages/token-tooltip-alt), [Lancer Alternative Sheets](https://foundryvtt.com/packages/lancer-alternative-sheets), [Token Action HUD LANCER](https://foundryvtt.com/packages/token-action-hud-lancer), [Lancer Weapon FX](https://foundryvtt.com/packages/lancer-weapon-fx), [Draw Steel: Combat Tools](https://foundryvtt.com/packages/draw-steel-combat-tools), [Draw Steel: CTLib](https://foundryvtt.com/packages/draw-steel-ctlib), [Draw Steel: Ability HUD](https://foundryvtt.com/packages/draw-steel-ability-hud), [Draw Steel Plus](https://foundryvtt.com/packages/draw-steel-plus), [Draw Steel: Hideout](https://foundryvtt.com/packages/draw-steel-hideout), [Draw Steel: Encounter Builder](https://foundryvtt.com/packages/draw-steel-encounter-builder), [Draw Steel: Battle Log](https://foundryvtt.com/packages/draw-steel-battle-log), [Draw Steel: Resources UI](https://foundryvtt.com/packages/draw-steel-resources-ui), [Draw Steel: Token Override](https://foundryvtt.com/packages/ds-token-override), [Global Progress Clocks](https://foundryvtt.com/packages/global-progress-clocks), [Draw Steel: Combat Tracker](https://foundryvtt.com/packages/draw-steel-combat-tracker).

## Two-hour first pass

Character building and Foundry setup happen before the session. This schedule is a sampler, not enough time to judge either game conclusively.

| Time | Activity |
| --- | --- |
| 0:00 to 0:10 | Explain the goal. Remind everyone to judge the fiction and table experience as well as mechanics. |
| 0:10 to 0:50 | Draw Steel: brief orientation, a compact tactical encounter, and one short noncombat test such as a montage or negotiation. |
| 0:50 to 0:55 | Break and switch Foundry worlds. |
| 0:55 to 1:35 | Lancer: brief orientation, a compact mech encounter with an objective, and one short pilot-focused test outside the mech. |
| 1:35 to 2:00 | Private reactions, then group discussion. Record what was observed and what still needs testing. |

Use comparable pressure rather than identical mechanics: each encounter should have a clear objective, meaningful positioning, and at least two enemy roles. Keep the maps and number of combatants modest. For Lancer, include a meaningful terrain or cover decision. For Draw Steel, exercise its turn flow, conditions, and a group of opponents.

If the group wants a fairer comparison of full combat pacing or GM workload, use the second two-hour session for the system that got less time or left the most questions. A two-hour sampler should not by itself settle the choice.

## Debrief prompts

Each person can privately note a few words or a 1–5 rating, then give evidence for their reaction:

- Did character creation make sense and offer appealing choices?
- During play, could you make decisions without frequent help or tab switching?
- Did the tactical choices feel interesting? Did turns move at a comfortable pace?
- Did the game support the kind of scenes and character moments you want, including outside combat?
- How well did Foundry support play? What had to be tracked elsewhere or fixed by hand?
- How much prep, rules lookup, and troubleshooting did the GM need?
- Would you choose to play another session? What would you want to test next?

Do not treat differences in familiarity with fantasy or science fiction as evidence about rules quality. Record genre preference separately from play and VTT observations.

## Observations

No playtest observations or system decision have been recorded yet.
