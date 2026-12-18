---
name: session-prep
description: Propose a session time, settle it with the party, then schedule copy-ready reminders from the confirmed date.
---

# Session scheduling

Use this workflow when planning a session date, posting the party schedule check, or arranging its reminder sequence. Reminders are private prompts for the GM to copy and post. Never post to the party automatically.

## Editable game-day reminder

Keep the wording here editable. For each session, replace the placeholders with its numeric Unix timestamp and confirmed links. Choose the Discord timestamp style (`F` or `R`) for the message's purpose.

```md
@Party Game time __**<t:UNIX:STYLE>!**__ Here are your links:

[Foundry](FOUNDRY_URL)
[Google Meet](MEETING_URL)
```

## Propose a date

1. If no proposal is supplied, use 8:00 PM Pacific time on the next Tuesday strictly after today's date in `America/Los_Angeles`. If today is Tuesday, use the Tuesday one week later. Treat “PST” as Pacific local time, so `America/Los_Angeles` observes daylight saving time when applicable.
2. Present the proposed date and time clearly. The date remains tentative until the party's replies settle it.
3. Use a Unix timestamp for the proposed instant in the schedule-check copy:

   ```md
   # @Lancers Schedule check!
   Hit this :robot: if <t:UNIX:F> works for you!
   ```

4. Set a private, one-off reminder for four days before the proposed session, at 8:00 PM in the proposal timezone, with the copy-ready schedule check. If that point has passed, say so and provide the message to send now instead of creating a past-due reminder.
5. Wait for the GM to report the party's replies. Do not infer consensus or monitor the channel. If the replies do not establish one exact date, time, and timezone, ask the GM to resolve the ambiguity before scheduling follow-ups.

## Schedule follow-ups

After the GM confirms the session start:

- Recalculate the Unix timestamp from the confirmed date, time, and timezone. Do not reuse example timestamps or a timestamp from a superseded proposal.
- Verify the timestamp resolves back to the exact confirmed instant before using it in messages.
- In that session's log, record the confirmed local start date/time with its IANA timezone, the numeric Unix timestamp, and the World Time Buddy URL. Keep the timestamp numeric; add Discord `<t:UNIX:F>` or `<t:UNIX:R>` markup only when composing a message. Update the record if the session time changes. Leave the World Time Buddy URL blank until the GM supplies it.
- Set a private reminder two days before, at 8:00 PM Pacific (or the confirmed session timezone), to prepare and post the player-facing microfiction. End its copy-ready text with `Make your next move __**<t:UNIX:R>**__!!`.
- Include microfiction in the reminder only if the GM supplied or approved it. Do not mine `Hidden Fronts.md` for player-facing content or invent campaign events.
- Set a private reminder on the session date at 5:00 PM in the confirmed session timezone. Include the copy-ready links message from the editable template above, using the session's numeric timestamp and the appropriate Discord style.
- Use links the GM supplies or confirms for that session. Never guess a meeting link, and do not write passcode-bearing links into tracked workflow files.
- If a reminder date has already passed, report that and create only reminders that are still useful.

Use one-off scheduled prompts for these dates, not a repeating weekly automation. If the party changes the date or time, cancel the superseded session reminders, calculate a new timestamp, and recreate the remaining reminders. Check existing automations first to avoid duplicates. Report the scheduled reminder times and any missed steps.
