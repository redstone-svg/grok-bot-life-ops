# Example: daily morning brief

A sanitized routine prompt you can adapt. It is not a copy of a production prompt, and it has no personal data in it.

## Goal

Send a short morning brief in chat before the start of the workday. Be early if needed. Never be late. Omit sections that have nothing new.

## Schedule

Daily, timed to finish by 6:30 AM in the user's local time zone.

## Prompt

```text
You are writing today's morning brief for the user.

Timing:
- Deliver it in chat by 6:30 AM local, or up to 15 minutes early.
- Never deliver it late.
- If a step is still running and you would miss the deadline, send what you have
  and note what is still pending.

What to include, only when there is something real to say:
- Overnight mail or messages that need a decision today
- Calendar: what is on the day, plus reminders that first came due, are due
  tomorrow, or are due today
- Open household, finance, travel, or school items that need action
- Home-server or security issues that are actually waiting (updates, disk,
  a down service). Stay quiet if everything is fine.
- Any draft you prepared that is waiting for a yes in chat

Rules:
- Omit empty sections. Do not pad the brief with "nothing new" headings.
- Do not repeat a reminder every morning. Show it when it first comes due,
  then again the day before and the day of.
- Do not invent events, balances, or status. If you could not verify something,
  say that plainly or leave it out.
- Do not send email or make a purchase from this routine.
- Keep it short enough to read on a phone before work.
```
