# C. Economic feasibility

*Alihan · POC 10.2*

The calculation takes the career center's perspective. All amounts are in Turkish lira (TRY) and are planning estimates, not measured data. The first year counts the full development cost and 12 months of operation.

## C.1 First-year costs and benefits

Day rates (TRY per person-day): project manager (PM) 7,000, UX and accessibility specialist (UX) 6,000, developer (Dev) 6,000, tester (QA) 5,000. Person-days come from section B.2.

| Item | Basis and calculation | Unit | Period | Amount (TRY) |
|------|----------|----|----|---:|
| WP1 Requirements and criteria | 6 PM × 7,000 + 4 UX × 6,000 + 2 QA × 5,000 | TRY/person-day | Weeks 1–2 | 76,000 |
| WP2 Accessible design and prototype | 12 UX × 6,000 + 2 Dev × 6,000 | TRY/person-day | Weeks 2–4 | 84,000 |
| WP3 Core platform | 44 Dev × 6,000 + 4 PM × 7,000 | TRY/person-day | Weeks 3–8 | 292,000 |
| WP4 Task-based scoring | 20 Dev × 6,000 + 2 UX × 6,000 + 2 PM × 7,000 | TRY/person-day | Weeks 6–9 | 146,000 |
| WP5 Verification and fixes | 18 QA × 5,000 + 4 UX × 6,000 + 8 Dev × 6,000 | TRY/person-day | Weeks 8–11 | 162,000 |
| WP6 Training and pilot launch | 6 PM × 7,000 + 4 Dev × 6,000 + 2 QA × 5,000 | TRY/person-day | Weeks 11–12 | 76,000 |
| **One-time development cost** | **140 person-days** | | **Once** | **836,000** |
| Hosting and backups | 12 months × 5,000 | TRY/month | 1 year | 60,000 |
| Maintenance | 2 developer-days a month: 24 × 6,000 | TRY/person-day | 1 year | 144,000 |
| User support | 3 hours a week for 50 weeks: 150 × 400 | TRY/hour | 1 year | 60,000 |
| **Annual operating cost** | | | **1 year** | **264,000** |
| **First-year monetary benefit** | 400 students × 5 applications × 45 minutes saved = 1,500 staff hours × 400 | TRY/hour | **1 year** | **600,000** |
| **First-year net benefit** | 600,000 − (836,000 + 264,000) | | **1 year** | **−500,000** |

**Sources of the estimates**

- **Day rates.** Published averages for software developers in 2026 are about TRY 70,000 a month (Kariyer.net 71,976; Eleman.net 68,900). The sites do not clearly state whether this is net or gross. We treated it as net and added tax and employer contributions, which gives about 119,000 a month. Divided by 21 working days, this is about 5,700, rounded up to 6,000. The other rates are our assumptions relative to this one.
- **Staff hour.** TRY 400 is our assumption. It corresponds to an employer cost of about 67,000 a month for 168 hours.
- **Time saved.** We assume that staff spend about 60 minutes on each application today: receiving it, checking documents, forwarding it, chasing replies and answering status questions. On the platform we expect about 15 minutes.
- **Number of applications.** 400 active students is the adoption assumption in section D.4. Five applications per student in a year is our assumption.

## C.2 Investment decision

The first year is negative because the whole development cost falls into it. From the second year, the platform gains 600,000 − 264,000 = **336,000 a year**, so the development cost is recovered in 836,000 ÷ 336,000 = **2.5 years**. We set the limit at three years, because a small web platform is likely to need major renewal after that time.

**Decision: invest, with a checkpoint at the end of week 2.** The saving of 45 minutes is the least certain input. To pay back within three years, the platform needs a yearly benefit of 264,000 + 836,000 ÷ 3 = 542,667. This equals about 1,357 staff hours, or **41 minutes per application**. WP1 therefore measures how long the current process takes. If the expected saving is below 41 minutes, the project stops before most of the development starts. At that point less than 20% of the development budget has been spent.

The benefit is real only if the career center uses the saved hours for other work, or avoids overtime or hiring. The center should confirm this before it approves the budget. Fairer selection and easier access are also benefits, but we did not give them a monetary value.

## C.3 Benefit 25% lower, costs unchanged

| | Base case | Benefit 25% lower |
|------|---:|---:|
| First-year benefit | 600,000 | 450,000 |
| Development and operating cost | 1,100,000 | 1,100,000 |
| **First-year net benefit** | **−500,000** | **−650,000** |
| Gain in each later year | 336,000 | 186,000 |
| **Payback time** | **2.5 years** | **4.5 years** |
| Within the three-year limit? | Yes | No |

**The decision changes.** With a benefit of 450,000, the project would still recover its cost, but only after 4.5 years. This is beyond our limit, so we would not invest on financial grounds. A 25% lower benefit means saving about 34 minutes per application, which the week 2 checkpoint is designed to detect before the main cost occurs.
