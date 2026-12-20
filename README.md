# Inclusive Internship Application Platform

Group assignment for **CSE4123 / CSE4125 Software Engineering**: a project and business plan for an accessible internship application platform for a university career center. No code or prototype is required.

**Deadline: Wednesday, 23 December 2026, 23:59.** One member submits the PDF report and the presentation file together.

## Deliverables

| Deliverable | Requirement | Where |
|---|---|---|
| Report | One PDF covering sections A–E, 6–8 pages excluding the cover (tables count) | Sections in `report/`, first full draft in [`report/report-draft.pdf`](report/report-draft.pdf) |
| Cover page | Course code; each member's name, student ID and contribution | `report/00-cover.md` |
| Presentation | 12 minutes + 3 minutes Q&A; every member speaks and justifies at least one decision | `presentation/presentation.pptx` |

The full brief is in [`docs/assignment-brief.md`](docs/assignment-brief.md).

## Team split

Each member writes one part of the report and presents the same part.

| Member | Report section | Presents (slides) | Time |
|---|---|---|---|
| [Sümeyye](members/1-sumeyye/README.md) | A: Accessibility and fair evaluation (POC 7.2) | 1–4 (opening, case, A) | ~3.5 min |
| [Murad](members/2-murad/README.md) | B: Software project plan (POC 10.1) | 5–7 | ~2.5 min |
| [Alihan](members/3-alihan/README.md) | C: Economic feasibility (POC 10.2) and D: Business model (POC 10.3) | 8–11 | ~3.5 min |
| [Mahmut](members/4-mahmut/README.md) | E: Differentiation (POC 10.4), merging the final PDF | 12–14 (E, summary) | ~2.5 min |

Open the folder behind your name first. It holds your guide (what to tell, what to know, likely questions), your transcript and a PDF of your slides. The running order and checklist are in [`docs/presentation-prep.md`](docs/presentation-prep.md).

## Sections depend on each other

Agree on the values in [`docs/shared-decisions.md`](docs/shared-decisions.md) first and use the same numbers everywhere.

- **B → C:** the development cost in C is the person-days from B's work-package table × the day rate per role.
- **C → D:** the funding model in D must cover the annual operating cost in C.
- **E → B:** the feature chosen for the first release in E must appear in B's scope and schedule.

## Grading

10 points in total. For each POC (7.2, 10.1, 10.2, 10.3, 10.4): report 1.5 points, presentation 0.5 points. Each guide under `members/` says which decision that member must justify for the rubric.

## Timeline

| Date | Milestone |
|---|---|
| 18 Dec | Shared decisions agreed (scope, day rates, primary user group) |
| 20 Dec | Slides filled in, everyone practises, timed rehearsal |
| 21 Dec | Presentation |
| 22 Dec | Each member has reviewed and revised their draft section, numbers cross-checked, PDF exported again |
| 23 Dec, 23:59 | Submission |

## Working in this repository

Each member has a branch: `sumeyye`, `murad`, `alihan`, `mahmut`.

```
git clone https://github.com/Alihanesentas/cse4123-internship-platform.git
cd cse4123-internship-platform
git switch <your-branch>
```

- On your branch, edit only your own folder under `members/` and your own section under `report/`. Then open a pull request into `main`.
- `presentation/presentation.pptx` is the only editable copy of the slides. Git cannot merge two people's edits to it, so change it only on `main`, one person at a time, and tell the group first.
- The PDFs in `presentation/` and `members/` are exports for reading. Export them again after changing the slides.
- This repository is public. Do not commit student IDs or other personal data; add the IDs to the cover page only in the final PDF.
