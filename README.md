# Pacing Timer — Lecture Countdown

![Pacing Timer](social-preview.png)

A single-file HTML/JavaScript pacing timer for lectures, training sessions, and presentations. Load a CSV agenda and the timer runs sequential per-topic countdowns, keeping the session on schedule without clock-watching.

![Screenshot](screenshot.png)

## The problem

In a long session with many topics, presenters drift: early topics overrun and later ones get squeezed. Watching a wall clock and mentally re-checking an agenda is distracting and unreliable. This tool sequences the whole agenda automatically and shows, at a glance, whether you are ahead or behind.

## How it works

- Upload a CSV itinerary (the parser reads the Topics, Sub-Topic, and Time Allocation (Min) columns). The full agenda renders as a schedule table with a total session time.
- Press start and each subtopic counts down in turn, auto-advancing at zero. An overall HH:MM:SS timer tracks the whole session.
- The sticky header shows the active subtopic, colour-coded by remaining time: green above 50%, orange above 25%, red below that.
- Click any future row to jump straight to that topic (skipped rows are marked complete). A compact view shows just the current, next, and following subtopics.
- Quick notes can be captured per subtopic during the session (saved in localStorage) and exported afterwards as a standalone HTML session-notes report.

## How to use

Open `PacingTimer_v10.html` in a browser — no installation or server needed. Upload your agenda CSV and press Start.

## Version

This is v10, the current version, polished over ten versions of iteration — including a recovery in v9 from a structural corruption that had crept into v8. The full "how it works" record and per-version history are in [CHANGELOG.md](CHANGELOG.md).

---

© Keith Wong. All rights reserved. Published for viewing only — for use or licensing, contact The BIM Catalyst.
