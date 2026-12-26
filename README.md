# Head Start

A planner that clears your schedule before exams, so the days before a midterm are only for studying.

Most reminder apps tell you when something is due. Head Start works backwards: it reserves study days before each exam, moves assignments and weekly prep out of the way, and gets deliberately annoying when it's time to start.

## What it does

- **Reserves study days.** Each exam gets its own days (4 by default), and two exams never share one.
- **Moves other work earlier.** Assignments are planned around study days, with a spare day before each study block and due date when there's room.
- **Handles weekly tasks.** Tutorial prep, labs and discussions repeat on their own and move earlier when they clash with exam study.
- **Works around busy days.** Tap a day you can't work and the plan shifts.
- **Warns about crunches.** Flags stretches of a week or more with almost no free days, and what to finish early to open them up.
- **Suggests what to get ahead on** when nothing is planned for today.
- **Learns your pace.** Compares planned days with logged days and suggests more realistic numbers.
- **Nags you.** A full-screen pop-up with a 15-second wait, a sentence to type, and a snooze button that runs away from your mouse. Only for things worth more than 10%.

## Running it

It's a single file with no dependencies or build step. Download `index.html` and open it in a browser.

Opened this way, your entries are saved in that browser only. These features work only when the app runs as a Claude artifact:

- Saving that syncs between devices
- Calendar file export
- Installing it as a Mac app, with notifications, a menu bar item and a floating pop-up

## How the planning works

1. Exams claim the free days closest to their date.
2. A spare day is kept before each block of study days.
3. Assignments fill the latest free days that are left, using a spare day only if there's no other room.
4. Weekly tasks go on the day before they're due, or earlier if that day is busy or reserved for exam study.

Built with Claude.
