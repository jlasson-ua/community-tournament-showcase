# Community tournament displays, built with Factory Droid

By Jeremy Lasson · Development snapshot: December 1, 2026

I’m building a tournament display application for nonprofit and community organizations, including youth sports programs. It puts schedules, court assignments, scores, standings, and brackets in one place, with layouts intended for gym TVs and browser access.

The immediate project is the OCA 3-on-3 basketball tournament on December 6, 2026. The same underlying technology is planned for a charity flag football tournament at the Baltimore Ravens’ stadium. That adaptation is upcoming, not a completed deployment.

## What it does

Tournament volunteers need to keep players and spectators informed while games happen across several courts. This app reads tournament data from Google Sheets, so an operator can maintain the event without editing the website for each result.

It uses static HTML, CSS, and vanilla JavaScript, with Google Sheets for data and an Apps Script write endpoint prepared for score-reporting integrations. The display itself is read-only.

Meaningful functionality includes:

- Round-robin court tiles, group standings, global seeding, and individual team schedules.
- A 12-team elimination bracket with four first-round byes, plus frozen-team lookup to keep bracket identities stable after score corrections.
- Sheet-controlled kiosk views, configurable display scaling, and sponsor rotation in both round-robin and bracket views.
- Visible data-error and offline warnings, retention of the last successful display, and a fresh data request when connectivity returns.
- A schedule and rules view covering the basketball event and its free-throw contests.

![Basketball tournament schedule section from a local development preview](tournament-schedule.png)

*Existing local preview of the 2026 schedule, cropped to the schedule section. This shows the display layout, not a verified production deployment.*

## How Factory Droid contributed

The repository began in December 2025. The clearest documented Droid work is the November 2026 preparation: reviewing the existing application, adapting reusable pieces from my softball tournament project, and implementing basketball-specific changes.

The workflow was concrete: Droid used read-only worker tasks for discovery and cross-project comparison, recorded findings and an event plan in Markdown, then edited the application with my review. We checked changes in the browser and preserved a session handoff for the remaining work.

Three examples show what changed:

1. **Wrong data looked like real results.** A failed Sheet request previously fell back silently to sample data. Droid replaced that behavior with visible errors and last-good-data retention, and ported fetch timeouts, retry backoff, and adaptive refresh from the softball project.
2. **The bracket assumed 16 teams.** Droid built the 12-team layout and seed-freeze support. It also fixed a tied championship result that could incorrectly name the away team as champion. A tied final now shows “Needs OT” and names no winner.
3. **The display needed event-day attention.** Droid added a missing bracket sponsor area, increased score size and muted-text contrast, and compressed oversized sponsor images. After I supplied the official rules, it updated the tiebreak logic and checked three tie cases against both the browser logic and Sheet script.

The Git history records these changes on November 29–30 with Factory Droid co-author attribution. I supplied event inputs, confirmed rules, reviewed outcomes, and controlled publication and deployment.

## Complete versus still in development

**Implemented and checked locally:** the updated display reads the 2026 Sheet. The recorded browser checks rendered 12 teams in three groups, 18 round-robin games, 11 bracket games, and all 12 team schedules with three games each, without uncaught page errors.

**Implemented, but not yet validated end to end:** the Apps Script write endpoint and seed-freeze workflow. Deployment, required Sheet setup, and rehearsal remain pending. Bracket advancement still requires operator updates.

**Still pending:** final 2026 sponsor assets, production deployment and gym-TV rehearsal, and the separate WhatsApp score-reporting integration. The flag football adaptation is future work.

The community value is practical: clearer information for players and spectators, a manageable workflow for volunteers, and visibility for sponsors supporting the events. I’m not claiming measured time savings or fundraising results. This submission documents working display functionality and real Droid-assisted improvements while event preparation continues.
