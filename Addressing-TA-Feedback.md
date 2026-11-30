# Part 3 Feedback: What We Addressed in Part 4

## AI declarations (item 2)

- Every AI use is now logged with the prompt, what Claude produced and the files changed (`AI_USAGE.md`).
- Multi-step sessions describe what changed after feedback, e.g. the cartoon scenes were redrawn.
- The declarations inside the test files now say what Claude helped with.

## Code documentation (item 3)

- Added the missing KDoc and introductory comments (2026-11-27).
- Added `@param`/`@return` tags and property KDoc across 48 files (2026-11-30).
- TODO: confirm every file has a purpose header and the Dokka file was generated following Lab 6.

## Test cases (item 4)

- Added user-story labels to tests (2026-11-27).
- Wrote tests for `01.13.02`, `01.14.01`, `02.12.01`, `03.08.01` and `03.12.01` (2026-11-29).
- Fixed the failing instrumented tests (2026-11-29) and the failing test cases (2026-11-30).
- Every user story has at least one labelled test.

## UML / OO design (item 5)

- Refined the UML and checked it against the repo.
- `AdminViewModels`, `CampsiteFormViewModel` and `ProfileViewModel` now list real attributes and methods.

## Product backlog (item 6)

- Part 3 and Part 4 stories are marked correctly.
- `01.13.01` is marked complete.
- The `03.06.01` description is added.

## UI mockups and storyboard (item 7)

- Simplified the mockups.
- Redesigned every screen to match the mockups (2026-11-29).
- Added cartoon campsite scenes, then redesigned Profile, admin, Manage Lottery and Alerts.
- The storyboard is updated to match the final app.

## Sprint planning (item 8)

- Meeting notes show who does what and the plan before each meeting ends.

## Demo: stories that couldn't be seen in the app (item 9)

- `01.04.01` to `01.04.03` and `01.05.01` to `01.05.02` now have screens: available dates, choose campsite and dates, decline, confirmation and CSV (2026-11-03 to 2026-11-06).
- Browse list and lottery flow fixed (2026-11-27), which covers the `01.01.06` join problem. You can now join from the details screen.
- TODO: confirm `02.04.01` and `02.04.02` are reachable in the app.

## Peer review form (item 11)

- Each member has filled it out.