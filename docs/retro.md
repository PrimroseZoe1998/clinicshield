# ClinicShield v1.0 retrospective

## What shipped

[ClinicShield v1.0](https://github.com/PrimroseZoe1998/clinicshield/releases/tag/v1.0)
was published on December 1, 2026, at commit fc2d09b. The prototype guides users
through a fictional clinic assessment, explains the provisional score,
prioritizes findings in Fix First, and exports an assessment report. ChiEAC's
handoff kit includes a product sheet, a guided report template, and a 60-minute
training outline.

## Lessons and improvements

| What we learned | What to change next time |
| --- | --- |
| A repeatable scenario made release verification easier. Lakeview returned a provisional 65/100, and opening the hosted PDF confirmed that score and its fictional content. | Keep a reference scenario and make opening key exports part of the release checklist. Record the tested commit and what was checked in each file. |
| Three unassisted pilot runs were reported at about four, two, and two minutes. Device, browser, and first-time status were unavailable. | Capture the revision, device, browser, scenario, and first-time status in one short form. Time app startup separately from the assessment. |
| The recorded demo supported both the handoff and outreach. Benjamin requested a short Instagram version after seeing the demo. | Prepare a short shareable clip alongside the walkthrough and bundle both with the release and kit links. |
| Delivery and handoff confirmation happen at different times. The kit was sent November 29, and confirmation is pending. | Keep one handoff record with the deliverables, date sent, and recipient's confirmation. |

## Open at closeout

The prototype is for fictional data only. Scores are provisional and framework
mappings are partial drafts. Hosted retention, logging, temporary-file handling,
concurrent session isolation, and broader accessibility remain unverified.
Primrose posted the demo on LinkedIn and sent Benjamin a 2:49 video for ChiEAC's
Instagram. Confirmation of final handoff receipt is pending.

See the [pilot report](pilot.md), [release verification](status/week-7.md#release-verification),
and [Buffer Week notes](status/week-8.md).
