# 3. Leave out times when the coach is busy

**Blocked by:** 2.

## What it makes work
Staff pick a coach, and times when that coach is busy on their Google calendar are no longer offered.

## Before starting
- n8n needs a Google Calendar connection.
- The coach must share their calendar with the studio Google account as free/busy.

## Acceptance criteria
- [ ] Staff can choose a coach from a short list.
- [ ] A time overlapping a busy block on that coach's Google calendar is not offered, with the reason "coach is busy".
- [ ] Only busy or free is read. Event titles and details are never fetched or shown.
- [ ] Events marked "free" in Google do not block a time.
- [ ] If the coach's calendar cannot be read, the screen says so and offers no times for that coach.
- [ ] Changing the coach updates the list.
