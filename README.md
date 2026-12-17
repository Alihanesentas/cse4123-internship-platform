# Inclusive Internship Application Platform

Group assignment for **CSE4123 / CSE4125 Software Engineering**: a project and business plan for an accessible internship application platform for a university career center. No code or prototype is required.

**Deadline: Wednesday, 23 December 2026, 23:59.** One member submits the PDF report and the presentation file together.

## Deliverables

| Deliverable | Requirement | Where |
|---|---|---|
| Report | One PDF covering sections A–E, 6–8 pages excluding the cover (tables count) | `report/` |
| Cover page | Course code; each member's name, student ID and contribution | `report/00-cover.md` |
| Presentation | 12 minutes + 3 minutes Q&A; every member speaks and justifies at least one decision | `presentation/presentation.pptx` |

The full brief is in [`docs/assignment-brief.md`](docs/assignment-brief.md).

## Team split

Each member writes one part of the report and presents the same part.

| Member | Report section | Presents (slides) | Time |
|---|---|---|---|
| Member 1 | A: Accessibility and fair evaluation (POC 7.2) | 1–4 (opening, case, A) | ~3.5 min |
| Member 2 | B: Software project plan (POC 10.1) | 5–7 | ~2.5 min |
| Member 3 | C: Economic feasibility (POC 10.2) and D: Business model (POC 10.3) | 8–11 | ~3.5 min |
| Member 4 | E: Differentiation (POC 10.4), merging the final PDF | 12–14 (E, summary) | ~2.5 min |

Replace "Member N" with names once everyone has confirmed.

## Sections depend on each other

Agree on the values in [`docs/shared-decisions.md`](docs/shared-decisions.md) first and use the same numbers everywhere.

- **B → C:** the development cost in C is the person-days from B's work-package table × the day rate per role.
- **C → D:** the funding model in D must cover the annual operating cost in C.
- **E → B:** the feature chosen for the first release in E must appear in B's scope and schedule.

## Grading

10 points in total. For each POC (7.2, 10.1, 10.2, 10.3, 10.4): report 1.5 points, presentation 0.5 points. The speaker notes on every slide list what that slide must cover for the rubric.

## Timeline

| Date | Milestone |
|---|---|
| 18 Dec | Shared decisions agreed (scope, day rates, primary user group) |
| 21 Dec | Every section drafted in `report/`, slides filled in |
| 22 Dec | Numbers cross-checked, PDF merged, timed rehearsal |
| 23 Dec, 23:59 | Submission |

## Working in this repository

- Write your section in its Markdown file under `report/`. Commit small and often so the group can see progress.
- `presentation/presentation.pptx` is a binary file and Git cannot merge two people's edits. Pull before you open it, tell the group when you are editing it, and commit and push as soon as you are done. Edit only your own slides.
- Bracketed grey italic text on the slides (for example `[Need 1]`) is a placeholder: replace it before submission. Each slide's speaker notes say who presents it and what it must cover.
