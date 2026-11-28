# 2. See the day's open times, using real GHL sessions

**Blocked by:** 1.

## What it makes work
Staff open the booking screen, pick a day, and see each time marked as offered or not offered under the floor rule, using the sessions that are really in GHL that day.

## Acceptance criteria
- [ ] The screen is reachable only after the staff sign-in.
- [ ] Picking a day loads that day's sessions from Private 1:1 Session and the two semi-private class calendars, through the existing n8n GoHighLevel helper.
- [ ] Times are listed across the studio's opening hours for that day.
- [ ] A time where a private would break the floor rule is shown as not offered, with the reason.
- [ ] If GHL cannot be reached, the screen says so and offers no times.
- [ ] No client names are shown on this screen.
- [ ] Nothing is written to GHL.
