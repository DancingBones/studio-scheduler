# 5. Confirm the booking and create it in GHL

**Blocked by:** 3, 4.

## What it makes work
Staff choose an offered time and press Confirm. One appointment appears in GHL on Private 1:1 Session, GHL sends its confirmation email, and the scheduler records which coach the session belongs to.

## Acceptance criteria
- [ ] Confirm is available only when a client, a coach and an offered time are chosen.
- [ ] The time is checked again at the moment of confirming. If it no longer fits, nothing is created and staff are told why.
- [ ] One appointment is created in GHL for that contact on Private 1:1 Session, with GHL's own slot check and notifications left on.
- [ ] The scheduler saves the client, coach, time and the GHL appointment id.
- [ ] Pressing Confirm twice creates only one appointment.
- [ ] If GHL refuses or cannot be reached, nothing is saved and the screen says the client is not booked.
- [ ] After a booking, that coach's time is no longer offered for another session.
- [ ] End-to-end check with the test contact "ty smith": the appointment shows in GHL and the confirmation email arrives. The test appointment is deleted afterwards.
