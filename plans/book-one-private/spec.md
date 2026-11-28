# Book one private session through the scheduler

## Problem
When staff book a private session in GoHighLevel (GHL), nothing checks whether the coach is free or whether the studio floor has room. Clashes are found after the client is already booked.

## Solution
A booking screen that sits in front of GHL. Staff pick a client, a coach and a day. The screen shows only the times that work. On confirm, a normal appointment is created in GHL on the existing Private 1:1 Session calendar, and GHL sends its usual confirmation email.

## User stories
1. As a staff member, I want to pick a client by name, so that the booking is attached to the right GHL contact.
2. As a staff member, I want to pick the coach for the session, so that the system checks that coach's time.
3. As a staff member, I want to pick a day and see only the times that work, so that I cannot choose a clashing time.
4. As a staff member, I want times where the coach has a personal event or lead call to be left out, so that I never book over them.
5. As a staff member, I want times where the floor is full to be left out, so that the studio is never overcrowded.
6. As a staff member, I want each time that is not offered to show its reason, so that I understand why.
7. As a staff member, I want to confirm a time and see the appointment in GHL, so that reminders and client messages keep working.
8. As a client, I want the same confirmation email as today, so that nothing changes for me.
9. As an owner, I want each booking to record which coach it belongs to, so that coaches can later see who they have.
10. As a staff member, I want a clear message if the booking could not be saved, so that I do not assume a client is booked when they are not.
11. As a staff member, I want a double press of Confirm to create only one appointment, so that clients are not booked twice.

## Decisions
- **Floor rule:** one class plus one private at the same time, or up to three privates when no class is running, never two classes. Checked on overlapping minutes, not only start times.
- **Session length:** a private is 45 minutes, matching the Private 1:1 Session calendar.
- **Where sessions come from:** the day's existing sessions are read from GHL (Private 1:1 Session and the two semi-private class calendars).
- **Coach busy time:** read from the coach's Google calendar as busy or free only, with no event details, plus any sessions the scheduler has recorded for that coach.
- **Creating the appointment:** through the GHL API with GHL's own slot check left on and notifications on. The appointment stays owned by the studio user, so GHL's per-hour limit is unchanged. Proven on 2026-11-28: create, move and cancel work, and the confirmation and reschedule emails fire.
- **Who the coach is:** GHL does not store the coach, so the scheduler keeps its own record of each booking it makes: client, coach, time and the GHL appointment id.
- **Connections:** GHL is reached through the existing n8n GoHighLevel helper. The app never holds GHL or Google credentials itself.
- **Access:** staff only, behind a shared sign-in.

## Testing
Tested from the outside, at three places:
1. **A clashing time is not offered.** With a busy block on the coach's Google calendar, that time is missing from the list and shows the reason.
2. **A full hour is not offered.** With a class and one private already in an hour, a second private is not offered there. With three privates and no class, a fourth is not offered.
3. **A confirmed booking reaches GHL.** Confirming a time for the test contact creates one appointment on Private 1:1 Session, and the confirmation email arrives.

A good test checks what staff see and what lands in GHL. It does not repeat the rule's own arithmetic.

## Out of scope
- Weekly repeating bookings.
- Class seats.
- BD private, BD only, VALD private and VALD only, and the machines.
- Held blocks for new classes and challenge cohorts, and open-for-leads blocks.
- The studio day view and the coach's own-week view.
- Writing the session to the coach's Google calendar.
- Moving or cancelling a booking from the scheduler.
- Bookings typed directly into GHL: they are read as existing sessions, but their coach is unknown.
- The Gym Launch account.

## Notes
- **Not yet decided:** where the app is hosted. Ticket 1 can be built and tested without hosting; tickets 2 onward need it to be demoed.
- **Not yet checked:** whether n8n has a Google Calendar connection, and whether coaches will share free/busy with the studio Google account. Ticket 3 depends on both.
- **Not yet tested:** reminders before a session, showed and no-show, and the class calendars, for appointments made through the API.
- A clickable mock-up of the full design exists; this slice is its "Private session, one time" path only.
- The test contact for GHL is "ty smith".
