# B. Software project plan

*Murad · POC 10.1*

## B.1 Scope

| In the first release | Deferred until after the pilot |
|---|---|
| Accessible application form with file upload | Criterion-by-criterion feedback to applicants |
| Listings, verified by the career center before publication | Mobile app; the website works in a phone browser |
| Application status page and e-mail updates | Links to employers' own HR systems |
| Task-based scoring with hidden identity (feature chosen in section E) | Automatic matching or ranking of applicants |

The first release contains what one complete application needs, from the listing to the decision. We deferred automatic ranking for two reasons. The team has 12 weeks and two developers, and a ranking would have to be checked for bias with data that does not exist before the pilot. In the first release, people score applicants.

**The pilot is complete when:**

- the platform has been used for one 14-week semester;
- at least 15 of the 20 employers have scored applicants on it;
- no critical accessibility defect is open, meaning one that stops a user from applying;
- the results for adoption, staff time saved and scoring agreement have been reported to the career center.

## B.2 Work packages

The team has two developers and three part-time roles: a project manager, a UX and accessibility specialist, and a tester. One person-day (PD) is one person working for one day.

| Work package | Weeks | Responsible role | PD | Deliverable | Depends on |
|-------|---|------|--|--------|------|
| **WP1** Requirements and criteria | 1–2 | Project manager | 12 | Agreed requirements, scoring rubric, timing of today's process | – |
| **WP2** Accessible design and prototype | 2–4 | UX and accessibility specialist | 14 | Prototype checked for accessibility | WP1 |
| **WP3** Core platform | 3–8 | Developers | 48 | Listings, application form, status page | First screens from WP2 |
| **WP4** Task-based scoring | 6–9 | Developers | 24 | Scoring module with hidden identity | WP1, application data from WP3 |
| **WP5** Verification and fixes | 8–11 | Tester | 30 | Test report, corrected defects | Finished parts of WP3 and WP4 |
| **WP6** Training and pilot launch | 11–12 | Project manager | 12 | Trained users, live pilot | WP5 |
| **Total** | | | **140** | | |

The 140 person-days are divided by role as follows: developers 78, UX and accessibility specialist 22, tester 22, project manager 18. Section C uses these numbers for the development cost.

The busiest period is weeks 3 to 9. Two developers have 70 working days in those seven weeks. WP3 and WP4 need 64 of them, so the plan is tight but feasible. Weeks 10 and 11 have free developer time that can absorb a delay.

## B.3 Verification schedule

| Week | Accessibility verification | Evaluation workflow test |
|--|---------|---------|
| 4 | Prototype: keyboard and screen reader check | |
| 8 | Working platform: the three criteria from section A.1 and an automated check | |
| 9 | | Sample applications scored by two evaluators; identity must stay hidden |
| 10 | | Third-evaluator rule, locked rubric and shortlist rule |
| 11 | Repeat of the week 8 tests after corrections | |

We test accessibility three times, not once at the end, because a problem found on a prototype is a design change. The same problem in finished code means rewriting it.

## B.4 Tools and infrastructure

- **Development:** GitHub for code and issue tracking, Figma for the prototype.
- **Operation:** a web server and a PostgreSQL database hosted by the university, with HTTPS and daily backups.
- **Testing:** axe for automated accessibility checks, NVDA for screen reader tests, Playwright for automated workflow tests.

## B.5 Risks

| Risk | Likelihood | Impact | Mitigation |
|-----|--|--|---------|
| Accessibility defects are found late and delay the launch | Medium | High | Test in weeks 4, 8 and 11, and reserve 8 developer-days in WP5 for corrections |
| Employers skip the scoring form and choose as they did before | Medium | High | The platform shows no shortlist until all scores are entered; employers are trained in week 12 |
| Applicants' personal data is exposed | Low | High | Access depends on the user's role, only necessary data is collected, and a review under the data protection law (KVKK) is completed before launch |
