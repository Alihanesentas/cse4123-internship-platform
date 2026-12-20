# A. Accessibility and fair applicant evaluation

*Sümeyye · POC 7.2*

The platform has two goals: every student can apply without assistance, and every applicant is judged on work that resembles the internship. This section turns both goals into requirements that can be checked.

## A.1 User needs and accessibility requirements

All pages must meet WCAG 2.2 level AA, the international web accessibility guideline. A guideline alone does not show that a real person can finish an application, so we also defined three user needs with their own tests.

| User need | Barrier in the application process | Software requirement | Acceptance criterion |
|------|-------|-------|--------|
| **Apply with a screen reader** (blind students) | Form fields have no labels, and an error is shown only by a red border | Every field has a text label. Each error is announced by the screen reader and linked to its field | Using the NVDA screen reader, a tester finds and corrects 3 of 3 errors planted in the form and submits it without sighted help |
| **Follow a listing without hearing** (deaf and hard-of-hearing students) | Listing videos have no captions, and some steps can be completed only by phone | A video cannot be published without captions. Every step, including contact with the employer, can be completed in writing | 100% of published videos have captions, and 0 application steps require a phone call |
| **Pause and continue later** (students with dyslexia, ADHD or fatigue) | The session ends while the student is working and a long form is lost | The form saves itself every 30 seconds, and a draft reopens where the student stopped | After 30 minutes without activity and a new login, 100% of the fields saved before the pause are restored |

The decision we consider most important is to test announced errors by hand. An automated checker can report a missing label. It cannot tell whether a student understands what went wrong and can fix it. For this reason the first criterion is a complete task performed with a screen reader, not a checker score.

## A.2 Discrimination risks in the employer's criteria

The employer wants to give initial screening points for three things. The intern will derive test scenarios from requirements and report defects clearly. None of the three criteria measures either task.

| Employer's criterion | Who could be disadvantaged | Why |
|-----|-------|----------|
| **Profile photo** | Applicants whose gender, ethnicity, age, religious dress or visible disability differs from what the evaluator expects, and applicants who do not want to share a photo | A photo carries no information about testing skill, but it shows personal characteristics before any work is read. This invites conscious or unconscious bias |
| **University reputation** | Students of small, new or regional universities, and students whose choice was limited by family income, location, disability or access to exam preparation | Reputation describes the institution, not the applicant. It rewards earlier opportunity a second time |
| **Previous unpaid internships** | Students who must earn money, care for family members or live where few internships exist | Only students who can afford to work without pay can collect this experience. The criterion measures financial support more than ability |

## A.3 Job-related criteria

Instead, every applicant for this internship completes the same short task. They receive a one-page description with five requirements and a sample screen that contains a defect. They write test scenarios for the requirements and one defect report. The task is designed to take at most 45 minutes and is never real work for the employer. A student who needs extra time requests it from the career center, and the employer sees only the submitted work, not the request.

| Criterion | Work product reviewed | Scoring rule |
|-----|----|----------|
| **1. Requirement coverage** (0–5) | Test scenarios | 1 point for each of the five requirements covered by at least one relevant scenario |
| **2. Checkable expected results** (0–3) | The same test scenarios | 3 = every scenario states a result that can be checked; 2 = at least half do; 1 = fewer than half do; 0 = none do |
| **3. Defect report clarity** (0–4) | Defect report | 1 point each for steps to reproduce, expected result, actual result, and a severity level with a reason |

The maximum is 12 points. The third criterion shows how the scores connect to the job: a developer can fix only a defect that can be reproduced, so each point stands for information the developer needs.

## A.4 Process control

**Two evaluators score every applicant separately, and neither can see who the applicant is.** The platform enforces this in four steps:

1. The rubric is locked before the first application is opened, so it cannot be adjusted to favor one person.
2. Name, photo, university and contact details stay hidden until scoring is complete.
3. An evaluator cannot see the other evaluator's scores before submitting their own.
4. If the two totals differ by more than 2 of 12 points, a third evaluator scores the work, and the median of the three totals is used. Otherwise, the average of the two totals is used.

The employer sees a shortlist only when all applicants for the listing have been scored.
