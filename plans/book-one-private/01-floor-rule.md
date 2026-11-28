# 1. Floor rule checker

**Blocked by:** nothing.

## What it makes work
Given the sessions already in the studio and a proposed private session, the system answers "fits" or "does not fit", with a plain reason.

## Acceptance criteria
- [ ] A new project is set up in the repository with a way to run tests and checks.
- [ ] One class plus no private: a private fits.
- [ ] One class plus one private: a second private does not fit, with the reason "a class and a private are already running".
- [ ] Three privates and no class: a fourth does not fit, with the reason "three privates are already running".
- [ ] Two privates and no class: a third fits.
- [ ] Overlap is judged on minutes: a 45-minute private starting at 9:30 counts against sessions running at 10:00.
- [ ] Sessions that only touch end to start do not count as overlapping.
- [ ] Cancelled sessions are ignored.
