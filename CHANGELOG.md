# Pacing Timer — Lecture Countdown — How It Works and Version History

A single-file HTML/JavaScript lecture countdown timer. A lecturer, trainer, BIM manager, or similar presenter uses it to keep a session on schedule by loading a CSV itinerary of topics, subtopics, and time allocations, then running sequential countdown timers for each subtopic. It solves the problem of manually watching a clock or rechecking an agenda during a long presentation, and adds lightweight note capture and export for session follow-up.

## How it works

- **Purpose and problem:** Keep a live lecture or training session on pace by sequencing multiple timed subtopics and showing current, next, and subsequent items.
- **Inputs:** A CSV file selected through the upload control. The parser expects columns at index 1 (`Topics`), index 3 (`Sub-Topic`), and index 4 (`Time Allocation (Min)`); it skips a header row if the first column is `session`. User notes are entered into textareas and saved per subtopic.
- **Key operations:** The code uses browser APIs including `FileReader.readAsText`, `Blob`, `URL.createObjectURL`, `localStorage`, `setInterval`/`clearInterval`, `setTimeout`, `document.querySelector`, `classList`, `addEventListener`, and `DOMContentLoaded`. It uses Tailwind CSS from CDN, Font Awesome 6 from CDN, Google Fonts Inter, and vanilla JavaScript functions such as `split`, `parseInt`, `isNaN`, `padStart`, `map`, `join`, `replace(/\n/g, '<br>')`, and `debounce`. It does not use Revit/pyRevit APIs.
- **Workflow:**
  1. On page load, `DOMContentLoaded` calls `clearData()` to reset state.
  2. The user uploads a CSV file; `handleFileLoad()` reads it with `FileReader`.
  3. `loadData(csvData)` parses rows into `timersData`, calculates `totalRemainingTime`, renders the full table, updates the overall timer, and enables controls.
  4. `startAll()` stops any prior timer, sets `activeTimerIndex` to `0`, then starts `runTimer()` and `runOverallTimer()`.
  5. Every second, `runTimer()` decrements the active subtopic, calls `updateDisplay()` and `updateActiveSubtopicHeader()`, and when it reaches zero advances to the next subtopic.
  6. `jumpToTopic()` allows clicking a future row to mark skipped rows complete and jump to that item.
  7. `toggleView()` switches between a full table and a compact table showing current, next, and subsequent subtopics.
  8. Notes are persisted in `localStorage` with `saveNotesDebounced()`, and `saveHtmlWithNotes()` downloads a standalone `PacingTimer_SessionNotes.html` notes report.
- **Outputs:** Rendered schedule tables, live per-subtopic MM:SS countdowns, an overall HH:MM:SS countdown, active subtopic colour-coded header, status messages, localStorage notes, and a downloaded standalone HTML notes file.

## Version history

### v1

- **Development focus:** Initial release based on the available code.
- **Improvements:** Introduced the basic CSV-pacing timer structure with topic/subtopic parsing, a schedule table, and timer cells with IDs for display updates.
- **Bugs fixed:** None evidenced.

### v2

- **Development focus:** Table column layout adjustments.
- **Improvements:** Changed column widths so Sub-Topic becomes `w-1/2` while Time (min) and Timer become `w-1/6`; applied matching `w-*` classes to the body-row cells.
- **Bugs fixed:** None evidenced.

### v3

- **Development focus:** Add a whole-session overall timer.
- **Improvements:** Added `overall-timer`, `totalRemainingTime`, `overallIntervalId`, `totalTimeSeconds`, `runOverallTimer()`, and `updateOverallDisplay()` with HH:MM:SS formatting. Restored `id="timer-display-${index}"` on subtopic timer cells so `updateDisplay()` can target them.
- **Bugs fixed:** Restored timer-cell IDs that were removed in v2, which were needed for per-row timer updates.

### v4

- **Development focus:** File-only loading and sticky header redesign.
- **Improvements:** Added sticky `.floating-header` controls with overall timer and active subtopic heading; moved upload, clear, start, and stop controls into the header; removed the CSV textarea/paste workflow in favour of `handleFileLoad()` and `loadData(csvData)`. Added a footer and a last-60-second `flash`/`nearing-time` indicator in `updateDisplay()`.
- **Bugs fixed:** None specific evidenced.

### v5

- **Development focus:** Replace flashing warning behaviour with colour-coded active-subtopic status.
- **Improvements:** Removed `.nearing-time`, `pulse`, `.flash`, and `flash-color` styles. Added `active-subtopic-bg-green`, `active-subtopic-bg-orange`, and `active-subtopic-bg-red`. Added `updateActiveSubtopicHeader()` using remaining percentage thresholds: >50% green, >25% orange, otherwise red. `runTimer()` now updates this header each second, and `clearData()` explicitly disables start/stop after reset.
- **Bugs fixed:** `clearData()` now explicitly leaves start/stop buttons disabled after reset.

### v6

- **Development focus:** Icon-based controls, tooltips, compact view, and persistent quick notes.
- **Improvements:** Added Font Awesome, tooltip styles, icon buttons with `aria-label`, `notes-area` CSS, `debounce()`, `saveNotesDebounced()`, and localStorage-backed notes. Added `toggle-view-btn`, a compact table showing current/next/subsequent subtopics, `toggleView()`, and `renderCompactTable()`. Split formatting into `formatTime()` for MM:SS and `formatOverallTime()` for HH:MM:SS.
- **Bugs fixed:** None evidenced; the start-all/stop-all disabled-state change made in this version is corrected in v7.

### v7

- **Development focus:** Compact view reliability and timer update efficiency.
- **Improvements:** Moved the message box to the top-left. Added `compact-timer-display-${index}` IDs and `updateCompactTimerDisplays()` to update only visible compact timers each second. Toggle button now changes between `fa-table` and `fa-list`. Compact textareas are populated with saved notes and receive direct input listeners after row creation.
- **Bugs fixed:** Corrected start-all/stop-all button disabled states during active timing. Fixed compact textarea note saving/loading by attaching listeners directly to the created elements.

### v8

- **Development focus:** The diff shows an attempt to add jump-ahead/completed-row behaviour, but the file became structurally malformed.
- **Improvements:** The inserted duplicate HTML contains `completed-row` CSS and `jumpToTopic(selectedIndex)` with clickable future rows, but this content is embedded as a second full HTML document inside the existing `stopAll` script block rather than cleanly integrated.
- **Bugs fixed:** None evidenced; the duplicated structure is itself a severe structural regression.

### v9

- **Development focus:** Clean up the v8 duplication and add saved-notes export.
- **Improvements:** Removed the malformed duplicate HTML/script structure. Added `save-html-btn` and `saveHtmlWithNotes()` to generate a downloadable `PacingTimer_SessionNotes.html` report using `Blob`, `URL.createObjectURL()`, and dynamic link creation. Added a Quick Notes column to the full table, adjusted compact view note width, and enabled/disabled the save button during load, start, and clear. Compact view note textareas now stop click propagation so editing does not jump rows.
- **Bugs fixed:** Removed the v8 second-document corruption, ensured full table re-render when returning from compact view, and prevented compact note textarea clicks from triggering row jump.

### v10

- **Development focus:** Make notes editable in the full table and read-only in compact view.
- **Improvements:** Full-table Quick Notes cells now use `<textarea class="notes-area">` with input listeners that save through `saveNotesDebounced()`. Compact view Quick Notes cells now use read-only `.notes-display` cells showing saved notes.
- **Bugs fixed:** Full-table notes are now editable and persisted, and clicking full-table note textareas no longer triggers row jump behaviour.
