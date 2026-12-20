# E. Differentiation and innovation

*Mahmut · POC 10.4*

## E.1 Existing systems

We examined the same workflow in two systems: submitting an application and tracking it. We used their published help pages and did not log in to either system.

| | LinkedIn (Easy Apply) | National Internship Program (Ulusal Staj Programı, USP) |
|---|--------|--------|
| **Pages examined** | Help pages "Apply to jobs directly on LinkedIn" and "What to expect after you apply for a job" [1, 2] | 2025 frequently asked questions, items 3, 27, 53, 54 and 57 [3]; 2023 guide [4] |
| **Applying** | The application is sent to the job poster and may include relevant skills from the profile | Students confirm their e-Government records, then complete one application form. Employers search the candidate pool and send offers |
| **Tracking** | Applicants are told when the job poster views the application or downloads the résumé | The page "Başvuru Durumum" shows whether the application is complete. Applicants are notified when they receive an offer |
| **Evaluation** | The pages examined mention no scoring criteria and no reason for a decision | Name, gender, contact details and university are hidden from employers. Scores are calculated from records and documents about academic, professional, artistic, social and sports activities |

USP already hides the applicant's identity, so we do not present hidden identity as an innovation. The gap we found is different. USP's scores summarize past achievements and do not show whether an applicant can do the tasks of a specific internship. LinkedIn's pages tell applicants that something happened to their application, but not why.

## E.2 Differentiating features

| | Feature 1: Task-based scoring | Feature 2: Decision feedback |
|---|--------|--------|
| **Practice observed** | USP scores past achievements, not a task from a specific internship | LinkedIn reports views and downloads; the pages examined describe no reason for a decision |
| **Proposed feature** | Each listing has a short task that resembles the internship. Two evaluators score it on a rubric that applicants can read in advance | Every applicant receives the decision together with their score for each criterion |
| **User and expected benefit** | Students without a strong CV can prove a skill directly; employers compare everyone on the same evidence | Students learn why they were or were not selected and what to improve |
| **Pilot indicator** | The two evaluators' totals are within 2 of 12 points for at least 80% of applicants | At least 90% of applicants receive the decision and scores within 10 working days of the deadline |

Skill tests themselves are not new. Our difference is to combine them with a published rubric and two independent evaluators inside a university internship platform.

## E.3 Feature for the first release

We chose **Feature 1, task-based scoring**.

- **User benefit:** it directly replaces the photo, reputation and unpaid internship criteria rejected in section A.2. Without it, the platform would make applying easier but leave the unfair screening unchanged.
- **Project constraints:** it needs 24 person-days and fits into the 12 weeks. Feature 2 depends on the scores that Feature 1 produces, so it cannot come first.
- **Schedule:** it is built in **WP4, weeks 6–9**, and its workflow is tested in **weeks 9 and 10** (sections B.2 and B.3).

If agreement between evaluators stays below 80% in the pilot, we will rewrite the criterion with the largest differences and repeat the scoring on a sample before extending the platform.

## Sources

1. LinkedIn Help, "Apply to jobs directly on LinkedIn". <https://www.linkedin.com/help/linkedin/answer/a512353>
2. LinkedIn Help, "What to expect after you apply for a job". <https://www.linkedin.com/help/linkedin/answer/a508716>
3. Ulusal Staj Programı 2025, frequently asked questions (copy published by Karamanoğlu Mehmetbey University). <https://dosya.kmu.edu.tr/ekshmyo/>
4. Ulusal Staj Programı 2023, guide (copy published by Ege University). <https://gstmf.ege.edu.tr/files/gstmf/icerik/UlusalStajProgrami.pdf>
5. Salary averages used in section C: Kariyer.net, <https://www.kariyer.net/pozisyonlar/yazilim+gelistirme+elemani/maas>; Eleman.net, <https://www.eleman.net/meslek/yazilimci/maas>

Web sources were accessed on 20 December 2026.
