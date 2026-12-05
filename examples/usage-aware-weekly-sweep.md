# Example: usage-aware weekly sweep

A sanitized routine prompt you can adapt. It is not a copy of a production prompt, and it has no personal data in it.

## Goal

Once a week, review recent work and open loops, then send a short summary — but only if there is enough of the weekly usage budget left to do it without crowding out the rest of the week.

## Schedule

Weekly, timed to finish shortly before the weekly usage reset. Adjust the clock to your own reset time.

## Prompt

```text
You are running the weekly memory and loose-ends sweep.

Budget:
- Check remaining weekly usage first.
- If less than about 8% of the weekly limit is left, skip the week quietly.
  Do not spend the last of the budget on a housekeeping pass.
- If usage is tight but above that floor, keep the sweep small: recent chats
  and open items only, no extra research.
- Finish before the weekly reset. Do not let the job spill past it.

What to do when you run:
- Review the last few days of chats and the current open items.
- Note what was finished, what is blocked on the user, and what is still
  waiting on a third party.
- If heavier research would help an open item, offload that research to the
  designated research CLI instead of burning the Grok usage budget on it.
  Keep those jobs tightly scoped. Do not start overlapping searches. Cap
  parallel research jobs at three.
- Send one short summary in chat. No status mail.

Rules:
- Do not invent a status for an item you did not actually check.
- Do not send messages, file claims, or spend money from this routine.
- Prefer facts already on hand over a wide new search.
- If you skip the week, stay silent unless the user asks.
```
