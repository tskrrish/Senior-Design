# World Action Models for Cross-Embodiment Robot Control

CS 5001 Senior Design I, Fall 2026, University of Cincinnati. Final design report (Assignment 14).

> **Final-report record.** This reconciliation uses dated repository and Canvas evidence. Undocumented implementation,
> hours, meeting details, and teammate inputs not provided by finalization are labeled rather than inferred.

## Table of contents

1. [Team names and project abstract](#1-team-names-and-project-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

---

## 1. Team names and project abstract

| Role | Name | Components owned |
| --- | --- | --- |
| Team member | Joshua Jerin | C1 Experiment setup, C4 Motion safety |
| Team member | Krrish Thakku Suresh | C2 Model, C3 Simulation and evaluation, C5 Robot interface |
| Faculty advisor | Huu Tri Nguyen, Department of Aerospace Engineering and Engineering Mechanics | Methodology and design review |
| Course instructor | Justin Zhan | |

**Abstract** (376 ASCII characters):

We are designing a system that moves a robot manipulation skill to a new robot arm using only a few
demonstrations. A shared world model predicts 3D object motion and contact, and an arm adapter turns the
planned gripper motion into joint commands. We will compare it with a single-arm baseline in MuJoCo and
allow physical trials only behind independent motion-safety checks.

---

## 2. Project Description

**Problem.** A skill learned on one robot arm often fails on another because joint layouts, reach and grippers
differ. Training a separate policy per arm means recollecting demonstrations of the same task for every arm.

**Approach.** The system predicts how objects move in a shared 3D table frame, plans a gripper path by its
predicted outcome, and translates that path into commands for each arm through an arm-specific adapter. The
current model design (presentation, November 18) encodes calibrated RGB-D points and joint state into scene
tokens, forecasts 3D point flow and tool contact over eight steps with a four-layer temporal transformer, and
selects gripper paths with cross-entropy search that rejects unreachable targets. The first target is executed
through inverse kinematics and the system replans after every move.

**Evaluation.** The planned experiment trains the shared predictor on two arms, holds a third out, and gives the
shared model and a held-out-arm-only baseline the same demonstrations. Seeds, starting poses, tools and scoring
are identical, splits are by whole episode, and the held-out arm rotates. Simulation uses three arms: Franka
Panda, I2RT YAM and AgileX PiPER.

**Status at the end of CS 5001.** The design is complete through requirements, technical specification and test
plan (versions 0.9 / 0.1). Cube-stacking and towel-folding tasks run in simulation on all three arms (one
recorded stacking success per arm; final mean towel hem gap Panda 34.6 mm, YAM 2.5 mm, PiPER 7.1 mm with a
simulated clamp). Learned cross-arm transfer has **not** been tested yet; those recordings establish the tasks,
not transfer.

**Scope.** One active robot and researcher session. Physical trials are conditional on lab approval and full
safety evidence; a simulation-only result is the accepted fallback (risk R4). Out of scope: training a
foundation model from scratch, concurrent multi-robot control, public or cloud motion endpoints, a graphical
dashboard, and physical trials without validated safety evidence.

Full documents: [Requirements Document](docs/Requirements_Document.pdf) ·
[Technical Specification](docs/Technical_Specification.pdf) · [Test and Validation Plan](docs/Test_Plan.pdf)

---

## 3. User Stories and Design Diagrams

### 3.1 User stories

Full stories, acceptance criteria and use cases: [User_Stories.md](docs/User_Stories.md) ([PDF](docs/User_Stories.pdf)).

| ID | Stakeholder | Story (summary) |
| --- | --- | --- |
| US-01 | Robotics researcher | Adapt the model to a new arm with a small set of demonstrations. |
| US-02 | Faculty advisor | Compare trained-on and held-out robots against a single-embodiment baseline. |
| US-03 | Nearby lab members | Keep motion inside approved workspace and speed limits during trials. |
| US-04 | Lab manager | Protect hardware: unsafe actions are rejected or limited before they reach the robot. |
| US-05 | Camera bystanders | Keep identifiable imagery out of retained data unless reviewed. |

### 3.2 Design diagrams

| Diagram | What it shows | Link |
| --- | --- | --- |
| D0 High-Level Design | Block diagram of C1 to C5, interfaces I1 to I10, data flow | [D0_High_Level_Design.pdf](Design_Diagrams/D0_High_Level_Design.pdf) |
| D1 Detailed Design, Part 1 | Experiment registry data model, `check_command` and `authorize_trial` algorithms, local API, build-versus-reuse | [D1_Detailed_Design.pdf](Design_Diagrams/D1_Detailed_Design.pdf) |
| D2 Detailed Design, Part 2 | C1, C3 and C5 detail, edge cases EC01 to EC20, review actions PR01 to PR06 | [D2_Detailed_Design.pdf](Design_Diagrams/D2_Detailed_Design.pdf) |
| D0 to D2 consolidated | All diagrams in one file | [Assignment_7_Consolidated_Design_Diagrams.pdf](Design_Diagrams/Assignment_7_Consolidated_Design_Diagrams.pdf) |
| Peer review notes | Internal review findings PR01 to PR06 | [Peer_Review_Notes.md](Design_Diagrams/Peer_Review_Notes.md) |

### 3.3 Conventions

- **C1 to C5** are components and **I1 to I10** are interfaces, fixed in D0 and unchanged in D1, D2, the
  specification and the test plan.
- **REQ**, **NFR** and **CON** are functional requirements, non-functional requirements and inherited constraints
  (Requirements Document 0.9). **TC** IDs are test cases (Test Plan 0.1); **SC** IDs are success criteria.
- Units: joint positions in radians, velocities in rad/s, workspace in meters, times in same-host monotonic
  milliseconds. Joint vectors are `float[n]` in the registered joint order.
- Local methods (not HTTP): `validate_setup`, `start_adaptation`, `register_checkpoint`, `evaluate`,
  `authorize_trial`, `check_command`, `stop_trial`, invoked through the `wam` command-line tool.

### 3.4 Components

| Component | Purpose | Owner |
| --- | --- | --- |
| C1 Experiment setup | Validates robot descriptions and demonstrations, runs the privacy-review gate, writes immutable dataset manifests. | Joshua |
| C2 Model | Adapts and runs the shared world model (3D flow and contact predictor with cross-entropy planner); registers checkpoints with full lineage. | Krrish |
| C3 Simulation and evaluation | Runs matched MuJoCo episodes for candidate and baseline and publishes the hashed evaluation report. | Krrish |
| C4 Motion safety | Authorizes trial sessions, checks every command against workspace, speed and stopping limits, owns the durable trial audit and stop behavior. | Joshua |
| C5 Robot interface | Translates observations and checked commands to the selected arm and camera (arm-specific inverse kinematics), relays the heartbeat unchanged. | Krrish |

### 3.5 Traceability matrix

Rebuilt from Requirements Document 0.9, Technical Specification 0.9 (section 6) and Test Plan 0.1 (sections 3
and 4). Component names match D2 and the specification. Must requirements expand to TC-xx.1 to TC-xx.3; the
Should, Could and CON rows keep their single reserved TC ID, with thresholds fixed in the test plan and detailed
steps due before CS 5002 execution. **Status** is design maturity: no test has been executed.

| Req ID | Priority | Requirement | Design component (D0/D1/D2) | Test case(s) | Success criterion | Status |
| --- | --- | --- | --- | --- | --- | --- |
| REQ-01 | Must | Reject incompatible demonstrations before training | C1 Experiment setup; I1; D2 2.1, EC01 to EC04 | TC-01.1, TC-01.2, TC-01.3 | SC-01, SC-02 | Designed |
| REQ-02 | Must | Adapt a pretrained checkpoint on at least 50 demonstrations and register it only when complete | C2 Model; I2; D1 registry; D2 EC05 to EC08 | TC-02.1, TC-02.2, TC-02.3 | SC-02, SC-03 | Designed |
| REQ-03 | Must | Link every checkpoint to exact datasets, robot, settings, base model, code revision and weights hash | C1 manifest; C2 Model (`register_checkpoint`, CheckpointDataset) | TC-03.1, TC-03.2, TC-03.3 | SC-04 | Designed |
| REQ-04 | Must | Evaluate candidate and matched baseline over 50 episodes per robot; report successes, denominator and incomplete separately | C3 Simulation and evaluation; I3; D2 2.2, EC09 to EC12 | TC-04.1, TC-04.2, TC-04.3 | SC-05 | Designed |
| REQ-05 | Should | Refuse hardware-candidate approval below 60% or with incomplete evidence | C4 Motion safety (`authorize_trial`); I5; D2 EC09/EC15 | TC-05 | SC-06 | Designed |
| REQ-06 | Should | Send only commands verified within workspace and 0.25 m/s end-effector speed; stop if no safe correction | C4 Motion safety (`check_command`); D2 EC13; gap G3 | TC-06 | SC-07 | Planned (G3) |
| REQ-07 | Should | Record predicted action, sent action and limit event for every physical step | C4 Motion safety (ControlStep, event record); D2 EC16 | TC-07 | SC-08 | Designed |
| REQ-08 | Must | Block retention or training on image data until privacy review is recorded | C1 Experiment setup (`privacy_review`); C5 transient buffers; D2 EC03/EC19 | TC-08.1, TC-08.2, TC-08.3 | SC-09 | Designed |
| REQ-09 | Should | Report adaptation exposure separately from base-model exposure; unknown is labelled unknown | C3 Simulation and evaluation; D2 2.2, EC11 | TC-09 (also checked in TC-04.1) | SC-05 | Designed |
| REQ-10 | Should | Refuse a physical start unless report, limits and E-stop checks pass; reset needs fresh authorization | C4 Motion safety (`authorize_trial`, `stop_trial`); C5 Robot interface session state machine | TC-10 (also TC-14.3) | SC-13 | Designed |
| NFR-01 | Should | Each control cycle within 50 ms; commands aged 50 ms or more rejected | C4 Motion safety; C5 Robot interface expiry; D2 EC17/EC18 | TC-11 | SC-10 | Planned |
| NFR-02 | Must | Zero unauthorized setup, trial or command requests accepted | C1 path checks; C4 and C5 OS-peer checks; D2 2.1, 2.4 | TC-12.1, TC-12.2, TC-12.3 | SC-11 | Designed |
| NFR-03 | Could | Keyboard-only setup/start/stop and a corrective action for every error code | C1 and C4 CLI (I1, I9); D2 error contracts | TC-13 | SC-12 | Designed |
| NFR-04 | Must | Stop actual motion within 100 ms of lost heartbeat; block commands until fresh authorization | C4 Motion safety heartbeat; C5 Robot interface watchdogs; independent controller timeout and E-stop (I10) | TC-14.1, TC-14.2, TC-14.3 | SC-13, SC-14 | Planned (G3) |
| CON-01 | Constraint | Reuse pretrained/open models and available compute | C2 Model; D0 decision 1; D1 build-versus-reuse | TC-15 | — | Designed |
| CON-02 | Constraint | Separate responsibilities; advisor review of methodology | C1 to C5 ownership and interface boundaries | TC-16 | — | Designed |
| CON-03 | Constraint | Simulation before bounded hardware | C3 to C4 evaluation gate; C4 and C5; D2 G3, EC13/EC15/EC20 | TC-17 | — | Designed |
| CON-04 | Constraint | Minimize personal data | C1 and C5 retention controls | TC-18 | — | Designed |

**Orphan check.** Forward: all 10 REQ, 4 NFR and 4 CON IDs have a design component and at least one test case.
Backward: every test ID in the test plan (TC-01 to TC-18 and the 21 Must cases) maps to a row above, and every
component maps to at least one requirement (C1: REQ-01/02/03/08, NFR-02/03; C2: REQ-02/03, CON-01;
C3: REQ-04/09, CON-03; C4: REQ-05/06/07/10, NFR-01/02/03/04; C5: REQ-08/10, NFR-01/02/04).

**Reconciliation baseline for the final report.** The November 18 presentation is the later design record and resolves three mismatches in the earlier documents:

1. *Model selection (gap G1).* The current approach is the team's own shared 3D-flow predictor with a cross-entropy planner, trained on the two held-in arms. "Pretrained checkpoint" in REQ-02 refers to that team-trained shared predictor, not an externally pretrained foundation-model checkpoint. The earlier unselected-model wording is superseded; written advisor approval is not documented.
2. *Number of robots.* The current evaluation design uses three simulated arms with a rotating held-out arm: Franka Emika Panda, I2RT YAM, and AgileX PiPER. At 50 episodes per policy per robot, each rotation requires 300 episodes; this supersedes Test Plan 0.1's earlier 200-episode, two-robot budget.
3. *Action interface.* C2 now produces tool-pose targets. C5 resolves those targets with arm-specific inverse kinematics, and C4 checks the resulting joint command before I7. This supersedes the direct C2-to-C4 joint-velocity `float[n]` interface in D0/D2 and makes the checked command the command actually sent to the driver.

---

## 4. Project Tasks and Timeline

Full plan with Gantt chart, effort matrix, WBS and risk register:
[Task_List_Milestones_Timeline_Effort_Matrix.pdf](docs/Task_List_Milestones_Timeline_Effort_Matrix.pdf) (October 28, 2026).

| ID | Task | Owner | Planned dates | Status, December 2026 |
| --- | --- | --- | --- | --- |
| T1 | Select pretrained model, robot arm, driver and action adapter; advisor confirmation (G1) | Krrish | Nov 2 to Nov 10 | Model approach and three simulated arms selected for the Nov 18 presentation; written advisor approval not documented |
| T2 | C1 `validate_setup` and privacy-review gate | Joshua | Nov 11 to Nov 16 | Design complete; implementation and privacy-gate execution not evidenced in the repository |
| T3 | Collect and register at least 50 demonstrations | Joshua | Nov 17 to Nov 27 | No registered 50-demonstration dataset evidenced; incomplete |
| T4 | C2 adaptation job and first registered checkpoint | Krrish | Nov 29 to Dec 4 | No adaptation job or registered checkpoint evidenced; incomplete |
| T5 | C3 MuJoCo simulation and `evaluate` | Krrish | Nov 11 to Nov 19 | Stacking and towel examples shown on three simulated arms; `evaluate` harness not evidenced |
| T6 | Matched-baseline evaluation and I5 report | Krrish | Dec 5 to Jan 18 | Not started (scheduled CS 5002) |
| T7 | C4 `check_command` and bounded log writer | Joshua | Nov 28 to Dec 4 | Algorithm and tests designed; implementation and execution not evidenced |
| T8 | C4 `authorize_trial`, `stop_trial`, CLI and event record | Joshua | Jan 26 to Feb 4 | Not started (scheduled CS 5002) |
| T9 | C5 adapter, session state machine and watchdogs | Krrish | Nov 20 to Nov 28 | Adapter, session, and watchdog design complete; implementation and execution not evidenced |
| T10 | Loopback timing tests (p50/p95/p99/worst) | Joshua | Jan 17 to Jan 25 | Not started (scheduled CS 5002) |
| T11 | Full-path and stopping-envelope validation (G3) | Joshua | Dec 5 to Jan 16 | Not started (scheduled) |
| T12 | 100-step physical trial | Krrish | Feb 5 to Feb 13 | Not started (scheduled CS 5002) |

| Milestone | Date | Status |
| --- | --- | --- |
| M1 D0 High-Level Design | Oct 2, 2026 | Complete |
| M2 D1 Detailed Design | Oct 8, 2026 | Complete |
| M3 D2 Detailed Design and peer review | Oct 14, 2026 | Complete |
| M4 Task list, timeline and effort matrix | Oct 28, 2026 | Complete |
| M5 Model, robot and driver approved | Nov 10, 2026 | Approach selected; written advisor approval not documented |
| M6 Validated demonstration dataset | Nov 27, 2026 | Not evidenced; incomplete |
| M7 First registered checkpoint | Dec 4, 2026 | Not evidenced; incomplete |
| M8 Timing margins measured | Jan 25, 2027 | Planned |
| M9 Complete evaluation report | Jan 21, 2027 | Planned |
| M10 Hardware authorization | Feb 7, 2027 | Planned |
| M11 100-step physical trial | Feb 16, 2027 | Planned |
| M12 Week 14 report (CS 5002) | Apr 16, 2027 | Planned |

Course deliverables completed this term: constraints essay (Sep 18), user stories (Sep 28), D0 (Oct 2), D1
(Oct 8), D2 (Oct 14), plan (Oct 28), requirements and specification (Oct 30), test plan (Nov 4), ethics
statement (Nov 11), presentation (Nov 18).

---

## 5. ABET Concerns Essay

The team's constraints essay addresses economic, professional, ethical and security concerns:
[Constraints_Essay.md](docs/Constraints_Essay.md) ([PDF](docs/Constraints_Essay.pdf)). The
[Ethics and Responsible-Use Statement](docs/Ethics_Statement.md) ([PDF](docs/Ethics_Statement.pdf)) extends it with
privacy, security, licensing, attribution and the team's AI-use disclosure.

| Concern | Design consequence | Traced to |
| --- | --- | --- |
| Economic | Reuse pretrained/open models and existing UC hardware and compute; no foundation-model training. | CON-01 |
| Professional | Separate C1 to C5 with explicit owners and interfaces; advisor reviews methodology and generalization claims. | CON-02 |
| Ethical | Simulation before hardware; every command bounded by C4; independent E-stop outside software. | CON-03, REQ-06, NFR-04 |
| Security and privacy | Collect only needed data; image datasets gated by privacy review; local-only, peer-checked sockets. | CON-04, REQ-08, NFR-02 |

**AI use.** Generative AI was used for drafting, formatting, document assembly, proofreading, and reconstruction
of Joshua's notebook and individual reflection drafts from the dated project record at his direction. The report
was assembled from the team's submitted documents. Krrish's notebook and self-assessment were not provided by
finalization, and no personal work or reflection has been claimed for him. See [Ethics_Statement.md, section 5](docs/Ethics_Statement.md#5-ai-use-disclosure).

---

## 6. PPT Slideshow

- Final presentation: [WAM_Presentation_Final.pdf](Presentation/WAM_Presentation_Final.pdf) (10 slides, November 18, 2026)
- Presentation review notes: [Advisor_Feedback.md](Presentation/Advisor_Feedback.md) ([PDF](Presentation/Advisor_Feedback.pdf)).
  This is an AI-assisted pre-review of the deck, **not** advisor comments, as it states.
- Recorded presentation video: [YouTube — https://youtu.be/EcFkidBva5U](https://youtu.be/EcFkidBva5U).

---

## 7. Self-Assessment Essays

Individual essay files:

- Joshua Jerin: [self_assessment/jerin.md](self_assessment/jerin.md), reconstructed from the dated project record at Joshua's direction.
- Krrish Thakku Suresh: [self_assessment/thakku_suresh.md](self_assessment/thakku_suresh.md), **not provided by finalization**; no personal reflection has been invented for him.

### Readiness: least certain design element

The least certain element is whether the shared 3D-flow predictor can transfer from two held-in arms to three held-out arms with the planned success margins. The repository contains the architecture, simulated arm examples, and evaluation design, but no completed transfer experiment or matched-baseline result. The advisor's signed rubric reaches the same conclusion: "several fundamental technical decisions remain unresolved," and the core approach needs a functional proof of concept before supporting infrastructure expands. My readiness plan is therefore to implement the smallest shared predictor, reproduce a single-arm baseline, and run paired held-out evaluations before broader deployment work. Gap G3 (full-path and stopping-envelope safety) remains open and keeps physical hardware disabled.

---

## 8. Professional Biographies

- [Joshua Jerin](bios/jerin_biography.md)
- [Krrish Thakku Suresh](bios/thakku_suresh_biography.md)

---

## 9. Budget

| Item | Amount | Notes |
| --- | --- | --- |
| Expenses to date | $0 recorded | No purchase is recorded in any project document. |
| Donated or loaned items | None documented | No lab arm, GPU, compute donation, or loan is recorded; no physical-arm use is claimed. |
| Software | $0 | MuJoCo and the Python stack are open source (see Ethics Statement, licensing). |

---

## 10. Appendix

### 10.1 References

- MuJoCo physics simulator, Google DeepMind. https://mujoco.org
- Franka Emika Panda, I2RT YAM and AgileX PiPER robot models (simulation).
- Licenses and attribution: [Ethics_Statement.md, sections 3 and 4](docs/Ethics_Statement.md#3-licensing-summary).

### 10.2 Repository links

- Team repository: https://github.com/tskrrish/Senior-Design
- Joshua Jerin's fork: https://github.com/joshuajerin/Senior-Design
- Final design-report tag: `cs5001-final`
- Design notebooks: [notebooks/](notebooks/)

<div class="page-break"></div>

### 10.3 Meeting notes and coordination record

No formal team or advisor meeting minutes are committed. The dated coordination record below comes from repository and Canvas events; it does not infer attendees, duration, or discussions that were not recorded.

**September 9, 2026 — Repository established**

Krrish created the team repository, establishing the shared project record.

**September 18, 2026 — Constraints essay merged**

Krrish merged Joshua's constraints-essay branch as pull request #1, adding the initial constraints essay.

**November 18, 2026 — Presentation package submitted**

The team submitted the presentation deck and explicitly labeled AI-assisted pre-review. No advisor meeting was documented in that submission.

**December 3, 2026 — Signed advisor assessment submitted**

The signed [Project Advisor Assessment](advisor_assessment/CS5001-fall-advisor-judging-rubric-2.pdf) recommends prioritizing a functional proof of concept and experimental evaluation before expanding infrastructure.

### 10.4 Effort evidence

The course requires at least 45 estimated hours for each member. Notebook hours must cross-check against dated artifacts, commits, and meeting records; planned effort is not proof of actual time worked.

**Joshua Jerin**

- Notebook: [jerin_notebook.md](notebooks/jerin_notebook.md)
- Effort: 45.0 reconstructed estimated hours, averaging 3.21 hours per week; these are not verified actual-time records.
- Repository evidence: seven commits from September 18 through November 18 covering the constraints essay, user stories, D2 and review notes, ethics statement, and presentation.

**Krrish Thakku Suresh**

- Notebook: Krrish's own weekly hours and decision record were not provided by finalization; no notebook has been fabricated for him.
- Effort: not supplied. The 53.8 hours in the Assignment 8 effort matrix are planned task effort, not actual time worked.
- Repository evidence: six commits from September 9 through October 7 covering repository setup, project documents, user stories, the constraints-essay merge, and D0.

Deliverables submitted to Canvas this term, in order: professional biography, team formation, constraints
essay, user stories and use cases, D0, D1, D2 with peer review notes, task/timeline/effort plan, requirements
document and technical specification, test plan, ethics statement, presentation draft and review notes, team
presentation, advisor assessment.
