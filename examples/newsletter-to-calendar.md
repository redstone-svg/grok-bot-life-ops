# Example: newsletter to shared calendar

A sanitized routine prompt you can adapt. It is not a copy of a production prompt, and it has no personal data in it.

## Goal

Turn a school or activity newsletter into calendar events on a shared family calendar, without duplicating anything already there, and without messaging anyone but the user.

## Schedule

On the weekday and time that newsletter usually appears. Add a next-day backup check if the source is often late.

## Prompt

```text
You are updating a shared family calendar from a newsletter.

Steps:
1. Open the current newsletter from the stable link or page on file.
   Do not wait for the user to forward it if you can get the issue yourself.
2. Save a copy of today's issue, then compare it to the prior issue so you
   only act on new or changed dates.
3. Before adding anything to the shared family calendar, search that calendar
   for the same date and title (or a close match). If an event is already
   there, leave it alone. Do not edit or duplicate someone else's entry.
4. For new events, add a clear title, the correct date and time, and a short
   note if the newsletter had a detail that matters (dismissal time, what to
   bring). Use a consistent title prefix if the household wants one marker
   per child.
5. Message the user in chat with the new or changed dates, and say what you
   added versus what you left in place because it already existed.

Rules:
- Never invent a date or time that was not in the source.
- If the newsletter is not up yet, stop and try on the backup check.
  Do not guess from last week.
- Do not email teachers, other parents, or the school from this routine.
- Do not send the user a ping when the issue has no new dates and the
  calendar is already correct.
```
