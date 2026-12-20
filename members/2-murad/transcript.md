# Transcript: Murad

The same text is in the speaker notes of each slide. Change any sentence you would not say yourself.

## Slide 5: Scope of the first release (~50 s)

The first release contains only what one complete application needs: an accessible form, verified listings, a status page, and task-based scoring. We deferred four things. Let me justify one of them, automatic ranking. We have 12 weeks and two developers. An automatic ranking would also have to be checked for bias, and we have no pilot data to check it with. So people score in the first release. The pilot is complete when it has run for one semester, 15 of the 20 employers have scored applicants, no critical accessibility defect is open, and the results have been reported to the career center.

*Not read aloud:* Justified decision: deferring automatic ranking.

## Slide 6: 12-week plan and work packages (~1 min)

The plan has six work packages and 140 person-days. We start with the requirements and the scoring criteria, because both the design and the scoring module depend on them. The core platform is the largest package, 48 person-days in weeks 3 to 8. The scoring module overlaps with it in weeks 6 to 9. The red diamonds are our tests. We verify accessibility three times: on the prototype in week 4, on the working platform in week 8, and again after fixes in week 11. We test the evaluation workflow in weeks 9 and 10. The week 4 test matters most, because changing a prototype is much cheaper than changing finished code. The two developers have 70 working days between weeks 3 and 9, and these two packages need 64 of them. That is tight, but feasible.

*Not read aloud:* Dependencies: WP2 needs WP1; WP3 needs the first screens from WP2; WP4 needs WP1 and the application data from WP3; WP5 needs WP3 and WP4; WP6 needs WP5.

## Slide 7: Risks, mitigations and tools (~40 s)

We rated three risks. First, accessibility defects found late. We reduce this with three test points and eight developer-days reserved for fixes. Second, employers may skip the scoring form and choose as they always did. So the platform does not show a shortlist until all scores are entered. Third, personal data could be exposed. This is less likely, but the impact is high, so access depends on role, and the data protection review comes before launch. Our tools are standard, and most are free.

**Then:** hand over to Alihan (slide 8).
