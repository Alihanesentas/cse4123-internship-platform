# Transcript: Sümeyye

The same text is in the speaker notes of each slide. Change any sentence you would not say yourself.

## Slide 1: An Inclusive Internship Application Platform (~20 s)

Good morning. We are presenting an inclusive internship application platform for a university career center. I will cover accessibility and fair evaluation. Then my teammates will present the project plan, the costs and business model, and what makes our solution different.

## Slide 2: The case and our goal (~40 s)

The career center wants one web platform. Students find internships, apply and track their status. Employers post listings and evaluate applicants. The career center verifies the listings and monitors applications. The pilot has 500 students and 20 employers, and the first release must be ready in 12 weeks. Our goal has two parts. Every student should be able to apply without assistance. And every applicant should be judged on work that resembles the internship, not on background.

## Slide 3: Accessibility requirements (~1 min)

We chose three needs with three different barriers. First, a blind student using a screen reader. If an error is only a red border, that student never learns about it. So every error is announced and linked to its field. Our test: with the NVDA screen reader, a tester must find and fix three out of three planted errors and submit. Second, a deaf student needs captions, and a way to do every step in writing. Third, students with dyslexia, ADHD or fatigue may need to pause, so the form saves itself. I want to justify the first decision. We test it by hand with a real screen reader, because an automated checker can tell us that a label exists, but not that the form can actually be completed.

*Not read aloud:* Justified decision: announced errors, verified by hand with NVDA.

## Slide 4: Fair screening criteria (~1.5 min)

The employer wanted to give points for three things. A profile photo says nothing about testing, but it invites bias about gender, ethnicity, age or disability. University reputation penalizes students whose choice was limited by money, location or exam access. Previous unpaid internships exclude students who had to work for pay or care for family. None of these shows whether a person can test software. So every applicant gets the same task: a one-page requirement and a screen with a defect. It takes at most 45 minutes, and extra time is available as an accommodation. We score three things. Does the applicant cover the five requirements? Does each scenario have an expected result that can be checked? And is the defect report clear? The total is 12 points. I want to justify the third criterion. The intern will report defects every day, and a developer can only fix a defect that can be reproduced. That is why steps, expected result, actual result and severity each earn one point. Finally, two evaluators score separately, without seeing who the applicant is. If they differ by more than two points, a third evaluator decides.

*Not read aloud:* Justified decision: the defect report criterion.

**Then:** hand over to Murad (slide 5).
