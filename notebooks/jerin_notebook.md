# Design Notebook: Joshua Jerin

World Action Models for Cross-Embodiment Robot Control. Team: Joshua Jerin, Krrish Thakku Suresh. Advisor: Huu Tri Nguyen.

> **Reconstructed.** Every entry below was reconstructed on December 8–9, 2026 from Canvas submission timestamps and repository commits. No entry was written during its week. Actual weekly hours were not preserved. At Joshua's direction, the hour figures below are reconstructed estimates allocated against the course's 45-hour target; they are not verified time logs. They total 45.0 hours, an average of 3.21 hours per week. The 56.5-hour figure in the Week 8 plan is planned effort, not proof of time worked.

---

## Week 1 (Assignment 1 due Sep 2)

- **Record:** Professional biography submitted to Canvas, Sep 2.
- **Worked on:** Professional biography and project interests, especially AI-agent tooling and useful working systems.
- **Decisions:** Described my technical background and the kind of project I wanted to pursue.
- **Hours:** 2.0 estimated hours.
- **Blocking:** No specific blocker is preserved in the record.

## Week 2 (Assignment 2 due Sep 9)

- **Record:** Team formation and project description submitted Sep 11; Krrish created the team repository Sep 9.
- **Worked on:** Team formation with Krrish Thakku Suresh and the world-action-model project topic.
- **Decisions:** Joined Krrish on World Action Models for Cross-Embodiment Robot Control and used the team repository as the shared record.
- **Hours:** 2.5 estimated hours.
- **Blocking:** The exact model, robot set, and implementation approach were not yet selected.

## Week 3 (Assignment 3 due Sep 18)

- **Record:** Commit `dd757ba` (Sep 18), merged by Krrish as PR #1; constraints essay PDF submitted Sep 18.
- **Worked on:** Advisor selection and the economic, professional, ethical, and security constraints essay.
- **Decisions:** Contributed the constraints-essay branch and documented reuse of open models, simulation before hardware, bounded actions, and minimal camera data as design constraints.
- **Hours:** 3.0 estimated hours.
- **Blocking:** Candidate models and lab interfaces still required confirmation.

## Week 4 (Assignment 4 due Sep 28)

- **Record:** Commit `80bff68` (Sep 28); user stories PDF submitted Sep 29.
- **Worked on:** User stories US-01 to US-05, stakeholders, acceptance criteria, and use cases.
- **Decisions:** Framed the researcher as the primary user and included the faculty advisor, lab operator, and protected subjects as stakeholders.
- **Hours:** 3.0 estimated hours.
- **Blocking:** Numeric generalization and timing thresholds remained draft targets.

## Week 5 (Assignment 5 due Oct 2)

- **Record:** D0 High-Level Design submitted Oct 2 evening ET; Krrish committed the same D0 PDF Oct 7.
- **Worked on:** D0 block diagram, five components C1 to C5, interfaces I1 to I10, and data flow.
- **Decisions:** Proposed ownership of C1 Experiment setup and C4 Motion safety; kept C4 separate from the model and made C5 the only component allowed to send robot commands.
- **Hours:** 3.0 estimated hours.
- **Blocking:** G1 still required the actual model, arm, driver, and adapter choices.

## Week 6 (Assignment 6 due Oct 8)

- **Record:** D1 Detailed Design submitted Oct 8 evening ET.
- **Worked on:** D1 experiment registry, `check_command` and `authorize_trial` algorithms, local API, and technology choices; reviewed my own effort estimates.
- **Decisions:** Corrected a duplicated security estimate, added omitted C3 documentation effort, and recalculated my planned share as 56.5 of 110 hours, or 51%.
- **Hours:** 3.5 estimated hours.
- **Blocking:** No measured timing budget or implemented registry existed yet.

## Week 7 (Assignment 7 due Oct 14)

- **Record:** Commits `c439080` and `470ffaf` (Oct 14); D2 submitted Oct 15 UTC.
- **Worked on:** D2 detail for C1, C3, and C5; edge cases EC01 to EC20; peer-review findings PR01 to PR06.
- **Decisions:** Kept must-fix safety issues open until command expiry, heartbeat timing, and compatibility checks could be tested.
- **Hours:** 3.5 estimated hours.
- **Blocking:** User-space scheduling, JSON serialization, and driver latency had not been measured.

## Week 8 (Assignment 8 due Oct 28)

- **Record:** Task list, milestones, timeline, and effort matrix submitted Oct 28 evening ET.
- **Worked on:** Tasks T1 to T12, milestones M1 to M12, PERT timeline, Gantt chart, effort matrix, WBS, and risks R1 to R8.
- **Decisions:** Accepted ownership of T2, T3, T7, T8, T10, and T11 in the plan; recorded 56.5 planned hours and the critical path through T1, T2, T3, T7, T11, T10, T8, and T12.
- **Hours:** 3.5 estimated hours; 56.5 hours is the plan, not an actual-time claim.
- **Blocking:** The schedule depended on model selection, demonstration availability, and driver feasibility.

## Week 9 (Assignment 9 due Oct 30)

- **Record:** Requirements Document and Technical Specification 0.9 submitted Oct 30 evening ET.
- **Worked on:** REQ-01 to REQ-10, NFR-01 to NFR-04, CON-01 to CON-04, MoSCoW priorities, interface contracts, registry and API tables, and traceability.
- **Decisions:** Connected requirements to named components and acceptance tests instead of leaving them as general goals.
- **Hours:** 3.5 estimated hours.
- **Blocking:** Earlier documents still contained unresolved model, arm-count, and action-interface mismatches.

## Week 10 (Assignment 10 due Nov 4)

- **Record:** Test and Validation Plan 0.1 submitted Nov 4 evening ET; document owner Krrish.
- **Worked on:** C1 and C4 cases in TC-01, TC-08, TC-12, and the C4 side of TC-14; success criteria SC-01 to SC-14.
- **Decisions:** Made privacy eligibility, command rejection, heartbeat expiry, and safe stopping explicit test conditions.
- **Hours:** 3.0 estimated hours.
- **Blocking:** No executed cross-embodiment or hardware-safety results were available.

## Week 11 (Assignment 11 due Nov 11)

- **Record:** Commits `c2a933c` and `8c75561` (Nov 11); ethics statement submitted Nov 11 evening ET.
- **Worked on:** Privacy, security, licensing, attribution, retention, and AI-use disclosure.
- **Decisions:** Required informed consent for identifiable recordings, private storage for demonstrations and checkpoints, and an explicit privacy gate before data became eligible.
- **Hours:** 3.0 estimated hours.
- **Blocking:** Actual dataset licenses, consent records, and retention execution still required implementation evidence.

## Week 12 (Assignment 12 due Nov 18)

- **Record:** Commit `1d38db3` (Nov 18); presentation and review notes submitted Nov 18 evening ET.
- **Worked on:** Presentation packaging and the explicitly labeled AI-assisted pre-review.
- **Decisions:** Kept the pre-review separate from advisor feedback and retained open issues instead of presenting them as advisor decisions.
- **Hours:** 3.5 estimated hours.
- **Blocking:** No documented advisor meeting or approval was attached to the draft-review record.

## Week 13 (Assignment 13 due Nov 18)

- **Record:** Team presentation PDF submitted Nov 18 evening ET. Recorded presentation: https://youtu.be/EcFkidBva5U.
- **Worked on:** Team oral-presentation submission and presentation materials. My individual speaking segments and peer-review entries are not recoverable from the preserved record.
- **Decisions:** Used the final ten-slide deck as the project summary and retained the distinction between simulated examples and unproven transfer.
- **Hours:** 4.0 estimated hours.
- **Blocking:** The speaking record, rehearsal log, and peer-review text were not found in the available submission or repository records.

## Week 14 (Assignments 14 and 15, due Dec 2)

- **Record:** Signed advisor assessment submitted Dec 3 UTC; final design report assembled Dec 8–9.
- **Worked on:** Advisor assessment, final design report, traceability reconciliation, and this notebook.
- **Decisions:** Reconciled the report with the later presentation and marked undocumented implementation and hours honestly rather than claiming completion.
- **Hours:** 4.0 estimated hours.
- **Blocking:** Krrish's notebook and self-assessment were not provided by finalization; actual implementation status is incomplete and the weekly time figures are estimates rather than preserved logs.

---

**Total estimated hours, Weeks 1 to 14:** **45.0 hours**, averaging **3.21 hours per week**. These figures were allocated retrospectively against the course target and are not verified actual-time records.

**Summary.** Across the fourteen weeks, my documented work moved from the biography and team topic through constraints, user stories, C1/C4 design, task planning, requirements, tests, ethics, presentation materials, and the final report. The clearest correction I made was to the effort model: removing duplicated security time, adding omitted documentation work, and recalculating my planned share. The main limitation is that the record is much stronger for design and documentation than for implementation or timekeeping. The next useful step is a minimal shared-predictor experiment and an honest baseline comparison before any broader deployment work.
