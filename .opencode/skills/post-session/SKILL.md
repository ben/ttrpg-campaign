---
name: post-session
description: Interview the GM after a session, clarify live notes, propose campaign-record updates for approval, then update and save the approved batch.
---

# Post-session review

Use this workflow after a session to turn rough capture into accurate, useful campaign memory. This is a new campaign; do not use or import material from another campaign.

## Gather only relevant context

1. Ask where the live capture is and which session it covers if that is not clear.
2. Read the live capture, the previous session's Log if one exists, `Campaign So Far.md`, and `Hidden Fronts.md`.
3. Search older notes only for names, events, agreements, or callbacks that are relevant to the current capture. Do not load the whole vault by default.
4. If an expected source is missing, say so. Do not fill gaps from assumptions.

## Clarify before editing

Compare the capture with the existing records. Separate:

- what the GM confirms happened at the table;
- what is uncertain, incomplete, or contradictory;
- exact wording that matters, such as a bargain or agreement;
- the GM's plans, theories, and possible future developments.

Ask concise, open questions about ambiguities. The GM may answer, defer, or leave a detail unknown. Never invent events, motives, dialogue, or connective details. Do not convert a prep idea or hidden-front possibility into campaign history.

## Propose and wait

Before writing, give a concise summary of the proposed changes, naming the records to be created or updated. Mention uncertainties and any source conflicts. A full diff is not required. Wait for explicit approval. If the GM changes or narrows the proposal, follow that direction and seek approval for any remaining substantive changes.

## Apply the approved changes

After approval:

- Create or update the Session Log as a clear record of confirmed table events.
- Update `Campaign So Far.md` only with established history that improves navigation; keep it concise and link to detailed Logs.
- Create or update an exact-term note when wording itself is authoritative, preserving the confirmed terms and linking the relevant Log when useful.
- Update `Hidden Fronts.md` only with GM-approved plans or possibilities, keeping them clearly separate from established events.
- Keep GM-only information out of any player-facing recap or message. Ask before preparing one if requested content or audience is unclear.
- Do not add a rigid session template, stale repeated sections, or a tracker just because a field is available.

## Verify and save

Review the changed records against the approved proposal and source notes. Check that uncertain details remain marked as such, no new facts were introduced, and GM-only material is not exposed. Inspect the Git diff, then commit and push the coherent approved batch. Do not include unapproved agent-proposed history or hidden-front changes. Report the records changed and any unresolved questions briefly.
