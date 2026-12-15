# Campaign Workspace

This is a blank-slate workspace for a new campaign. No setting, system, characters, plot, or events are established. Do not import or consult the previous campaign vault unless the GM explicitly asks; any such consultation is read-only and is not permission to migrate its material.

## Record authority

- **Session Logs** record what happened at the table. Clarify and polish, but never invent events or connective details.
- **Exact-term notes** are authoritative for agreements and other details where wording matters.
- **Campaign So Far** is a concise navigation aid for established history, not a replacement for session records.
- **Hidden Fronts** contains GM-facing plans, theories, and possibilities. It is not a record of what players have done.

Keep confirmed facts, uncertain details, and possible future developments distinct. If sources conflict, identify them and ask the GM rather than silently reconciling them.

## Editing and privacy

Before substantive changes to Session Logs, Campaign So Far, exact-term notes, or Hidden Fronts, summarize the proposed changes and wait for approval. Ask about unclear details; the GM may answer, defer, or leave them unknown. Never present an unapproved proposal as established campaign content.

Keep GM-only material separate from player-facing material. Do not expose hidden fronts in recaps or messages. Preserve the lightweight file-first workflow: add structure only when actual use demonstrates a need. Ask before broad moves, renames, or deletions. Do not create required session fields or system-specific mechanics before the game is chosen.

## Agent workflow

Use the relevant skill in `.opencode/skills/` for detailed procedures, including `session-prep` for scheduling and `post-session` for after-play review. Read only the current inputs and older notes relevant to the task; do not load the whole vault by default. Keep instructions concise and usable by a low-cost coding agent. Process review is opt-in: notice recurring friction, but do not change durable instructions or impose a new process without the GM choosing to discuss it.

## Git

This repository is the save and sync mechanism. It lives outside Dropbox; do not add Dropbox as a competing sync path. Track text and binary campaign assets. After coherent, approved work batches, inspect the changes, commit, and push without waiting for a separate save request. Human-authored changes may be included when they belong to the approved batch. Never commit unapproved agent-proposed history or hidden-front changes. Use Git history for recovery; do not create a second archive system. If assets make the repository unwieldy, discuss Git LFS before changing how they are tracked.
