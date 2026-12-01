# A tournament display platform for community sports, built with Factory Droid

By Jeremy Lasson · Development snapshot: December 1, 2026

I build and run tournament displays for nonprofit and community sports events. One codebase drives the gym or field TVs and the spectator view: live game tiles, standings, seeding, brackets, schedules, and sponsor rotation. Volunteers run everything from a Google Sheet, so nobody touches code on event day.

It has run two live events. It's being prepared for a third and adapted for a fourth.

| Event | Sport | Status |
|---|---|---|
| OCA 3-on-3, December 2025 | Basketball, 16 teams | Ran live |
| MDSC tournament, May 31, 2026 | Softball, 12 teams in 2 tiers | Ran live, with phone scorekeeping |
| OCA 3-on-3, December 6, 2026 | Basketball, 12 teams with byes | In final preparation |
| Charity tournament at M&T Bank Stadium (Baltimore Ravens), in the next few months | Flag football | Next adaptation, not started |

## What it looks like

**Pool play, softball (May 2026).** Final tier standings, the last games on each field, and a sponsor tile. This is the production site with real results from the event.

![Softball pool play standings and field results from the live production site](softball-pool-play.png)

**Elimination bracket, basketball (December 2025).** The completed 16-team bracket, champion, and team cards with eliminated teams marked. Real 2025 results, rendered locally by the current code.

![Completed 16-team basketball bracket with champion](basketball-bracket.png)

## How it works

- Static HTML, CSS, and vanilla JavaScript on Netlify. No build step and no server to keep alive.
- Google Sheets is the database. Displays read it through the Sheets API. An Apps Script endpoint handles writes.
- Each TV opens a kiosk URL. A control tab in the Sheet switches its view remotely, and a scale setting fits different screens.
- The sport-specific parts live in config and rendering: innings and tiers for softball, groups and byes for basketball. Each new sport means adapting those, not starting over.

## How Factory Droid contributed

Each event started from the previous event's code. Droid did much of the adaptation and hardening, and I reviewed and ran each event.

**Softball (May 2026).**
- Reworked the display for a large outdoor LCD: dark high-contrast theme, a minimum font size, a now-and-next ticker, and automatic view rotation that respects the Sheet's remote control.
- Wrote a load-test harness that runs concurrent score writes and Sheet reads, with snapshot and restore. We ran it against production before the event.
- Simplified the phone scorekeeper flow. Volunteer scorekeepers entered every score that day, and no save failures or support issues were reported.
- Reviewed the simulator and display work and found six problems before the event. The two critical ones: a field double-booked at 5:45 PM, and no way to score bracket games.
- Recovered `app.js` from Git history through a worker subagent when it broke two days before the event.

**Basketball (November 2026).**
- Ran read-only worker tasks to audit the basketball app and map which softball improvements could transfer.
- Replaced a silent fallback to sample data with a visible error banner. Before, a failed Sheet read could show fake scores on the TVs as if they were real.
- Built a 12-team bracket with byes for the top four seeds, and a seed freeze so a late score correction can't move teams in the bracket.
- Fixed a bug where a tied final named the away team champion. A tie now shows "Needs OT" and names no winner.
- Locked down the write endpoint: shared secret, locking, field allowlists, score validation, idempotency keys, and an audit log.

The project also keeps five custom droids for event prep: pre-event readiness checks, kiosk display tuning, schedule TSV editing, sponsor asset building, and scorekeeper link generation.

The Git history marks this work with Factory Droid co-author attribution. I supplied rules and event inputs, reviewed changes, and controlled every deployment.

## Done and still open

**Proven at live events:** displays, standings, seeding, brackets, kiosk control, sponsor rotation, and phone scorekeeping for softball.

**Built and checked locally, not yet used at an event:** the 12-team basketball bracket, seed freeze, and the hardened write endpoint. The December 6 rehearsal and deployment are still ahead.

**Not started:** the flag football adaptation, and a WhatsApp score-reporting bot that is in development separately.

**Recurring issue I'm tracking:** sponsor logos were cut off at the bottom of the softball kiosk several times. The basketball version now has a fixed-height sponsor strip. It still needs a test on real gym TVs.

## Why it matters

Small community tournaments rarely have a scoreboard budget. A volunteer with a laptop and a spreadsheet can now put live scores, standings, and sponsor recognition on every screen in the building. I'm not claiming measured time savings or fundraising results. The evidence is the two events that ran on it.
