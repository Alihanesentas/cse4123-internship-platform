# Murad: software project plan

**Slides 5–7 · about 2.5 minutes · POC 10.1 · report section [B](../../report/B-project-plan.md)**

[My slides](slides.pdf) · [My transcript](transcript.md) · [Full presentation](../../presentation/presentation.pdf)

## What to tell

| Slide | The audience must leave with |
|---|---|
| 5 | What we build now, what waits, and when the pilot counts as complete |
| 6 | Six work packages, 140 person-days, and tests spread through the plan |
| 7 | Three risks, each with a specific mitigation, and the tools |

**You must justify (rubric):** one scope or planning decision in light of the constraints. Yours is deferring automatic ranking: 12 weeks, two developers, and no pilot data yet to check a ranking for bias.

## What to know

- **Person-day:** one person working for one day. 140 person-days is the total effort, not the duration.
- **Work packages:**

| Package | Weeks | Person-days | Needs |
|---|---|---|---|
| WP1 Requirements, criteria | 1–2 | 12 | – |
| WP2 Accessible design, prototype | 2–4 | 14 | WP1 |
| WP3 Core platform | 3–8 | 48 | first screens from WP2 |
| WP4 Task-based scoring | 6–9 | 24 | WP1, application data from WP3 |
| WP5 Verification and fixes | 8–11 | 30 | WP3, WP4 |
| WP6 Training and pilot launch | 11–12 | 12 | WP5 |

- **Why it fits:** two developers have 70 working days in weeks 3–9. WP3 and WP4 need 64 of them.
- **Tests:** accessibility in weeks 4, 8 and 11; evaluation workflow in weeks 9 and 10.
- **Tools:** axe finds accessibility problems automatically, NVDA is a screen reader, Playwright runs automated browser tests, Figma is for design.
- **KVKK:** Turkey's personal data protection law.
- **Links to others:** Alihan's development cost uses your person-days. Mahmut's chosen feature is your WP4.

## Likely questions

**What happens if you fall behind?** The form, the status page and the scoring stay. E-mail updates are reduced first. Weeks 10 and 11 have spare developer time.

**Why not test accessibility once, at the end?** A problem found on the week 4 prototype is a design change. The same problem in week 11 means rewriting code.

**Why only 8 developer-days for fixes?** It is an estimate, about 10% of the 78 developer-days. The week 8 test shows whether it is enough.
