# Shared decisions

Values used by more than one section. These are the numbers on the slides; use the same ones in the report. When one changes, update it here and tell the owners of the sections that use it.

All amounts are planning estimates in TRY, not measured data.

## Decisions

| Decision | Value | Used in |
|---|---|---|
| Features in the first release | Accessible application form with file upload; listings verified by the career center; status page and e-mail updates; task-based scoring with hidden identity | B, E |
| Deferred until after the pilot | Criterion-by-criterion feedback, mobile app, links to employers' HR systems, automatic matching or ranking | B, E |
| Feature chosen from E | Task-based scoring (WP4, weeks 6–9) | B, E |
| Primary user group | Students | D, E |
| Who funds operating costs | The career center's annual budget, TRY 264,000; free for students and employers | C, D |
| Adoption assumption | 400 of 500 pilot students (80%) submit an application | C, D |
| Pilot length | One 14-week semester after the first release | B, D |
| Payback limit for the investment | 3 years | C |

## Work packages and person-days

| Work package | Weeks | Lead role | Manager | UX | Developer | Tester | Total | Deliverable | Depends on | Cost (TRY) |
|---|---|---|---|---|---|---|---|---|---|---|
| WP1 Requirements, criteria | 1–2 | Project manager | 6 | 4 | | 2 | 12 | Requirements, scoring rubric, timing of today's process | – | 76,000 |
| WP2 Accessible design, prototype | 2–4 | UX / accessibility | | 12 | 2 | | 14 | Tested prototype | WP1 | 84,000 |
| WP3 Core platform | 3–8 | Developers | 4 | | 44 | | 48 | Listings, application form, status page | WP2 (first screens) | 292,000 |
| WP4 Task-based scoring | 6–9 | Developers | 2 | 2 | 20 | | 24 | Scoring module | WP1, WP3 (application data) | 146,000 |
| WP5 Verification and fixes | 8–11 | Tester | | 4 | 8 | 18 | 30 | Test report, fixed defects | WP3, WP4 | 162,000 |
| WP6 Training and pilot launch | 11–12 | Project manager | 6 | | 4 | 2 | 12 | Trained users, live pilot | WP5 | 76,000 |
| **Total** | | | **18** | **22** | **78** | **22** | **140** | | | **836,000** |

- Accessibility verification: weeks 4, 8 and 11. Evaluation workflow tests: weeks 9 and 10.
- Capacity check: two developers have 70 working days in weeks 3–9; WP3 and WP4 need 64.

## Costs and benefit

| Item | Calculation | Amount (TRY) |
|---|---|---|
| Day rates | Manager 7,000; UX 6,000; developer 6,000; tester 5,000 | |
| One-time development cost | 18 × 7,000 + 22 × 6,000 + 78 × 6,000 + 22 × 5,000 | 836,000 |
| Hosting | 12 months × 5,000 | 60,000 |
| Maintenance | 2 developer-days a month: 24 × 6,000 | 144,000 |
| User support | 3 hours a week for 50 weeks: 150 × 400 | 60,000 |
| **Annual operating cost** | | **264,000** |
| **First-year benefit** | 400 students × 5 applications × 45 minutes = 1,500 hours × 400 | **600,000** |

| | Base case | Benefit −25% |
|---|---|---|
| Benefit | 600,000 | 450,000 |
| First-year net benefit | −500,000 | −650,000 |
| Yearly gain after development (benefit − operating) | 336,000 | 186,000 |
| Payback (836,000 ÷ yearly gain) | 2.5 years | 4.5 years |
| Within the 3-year limit? | Yes: invest | No: decision changes |

**Checkpoint at the end of week 2:** a 3-year payback needs a yearly benefit of 264,000 + 836,000 ÷ 3 = 542,667, which is 1,357 hours or about 41 minutes saved per application. If the timing in WP1 shows less, the project stops before most of the development budget is spent.

## Where the estimates come from

- **Developer day rate:** published 2026 averages are about TRY 70,000 a month ([Kariyer.net](https://www.kariyer.net/pozisyonlar/yazilim+gelistirme+elemani/maas): 71,976; [Eleman.net](https://www.eleman.net/meslek/yazilimci/maas): 68,900). The sites do not clearly say net or gross. We treat the figure as net, add tax and employer contributions (about 119,000 a month) and divide by 21 working days: about 5,700, rounded to 6,000. The other day rates are set relative to this one.
- **Staff hour, 400:** our assumption, about TRY 67,000 a month in employer cost over 168 hours.
- **45 minutes saved:** our assumption: about 60 minutes of manual handling today (receive, check documents, forward, chase replies, answer status questions) minus about 15 on the platform. WP1 measures it.
- **Hosting, maintenance and support volumes:** our assumptions.
