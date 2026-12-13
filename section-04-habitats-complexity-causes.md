# Section 4: Where poltertrons live: habitats, complexity and causes

*Status: draft v0.1, an independent proposal by Claude (AI) for review by Dave and Peabody. Under review; the subsection order differs from Outline 2.1 and is to be reconciled.*

**Key:** **[E]** established concept or decision · **[H]** working hypothesis · **[Q]** open research question · **(C)** proposal, not yet agreed.

## 4.0 Organizing idea

- **(C)** Section 3 asks what the user experienced. Section 4 asks where it could have come from and what let it reach the user. The experience report is the entry point, and the investigation works backward from it.
- **(C)** Three questions keep the section from turning into the largest possible fishbone: where does it live (habitat), what put it there (cause), and what let it persist or stay hidden (contributing condition).

## 4.1 Habitats and nesting sites

- **[E]** Poltertrons can live in any part of a technological system: components and circuits; hardware, firmware and software; operating systems and applications; communications and networks; interfaces between otherwise functional systems; integrated systems and infrastructure; human-machine interactions; and environmental and organizational conditions.
- **[H]** Growing complexity creates more nesting sites. A part can work correctly alone while its interaction with other parts produces unexpected behavior.
- **(C)** Habitat is where a poltertron lives or shows itself, not what caused it.
- **(C)** The habitats grouped into six layers:

| Layer | Typical nesting sites | Example |
|---|---|---|
| 1. Component and circuit | Parts, connectors, batteries, wiring | Dying mouse batteries; moisture at a capped trailer connector |
| 2. Software, firmware and data | Code, configuration, updates, models | Windows upgrade that loses the printer |
| 3. Integration and interfaces | Boundaries between working parts; mode changes | "Trailer disconnected" with no trailer; "sensor blocked" disabling adaptive cruise |
| 4. Communications and infrastructure | Networks, services, power | Voyager-style status confusion |
| 5. Human-machine interface | Displays, messages, icons, input conventions | CompuEdit l/1 and O/0 confusion; unfamiliar warning icon with unclear recovery |
| 6. Organization and environment | Processes, documentation, supply, weather, wildlife | AI-assisted intelligence report entering a military workflow; Brown Tree Snake and power lines; Fairchild 2101 second sources |

- **[H]** Complexity grows with interactions, not parts. Among n parts there are n(n−1)/2 possible pairwise interfaces. **(C)** Prior art: Perrow's interactive complexity and tight coupling (*Normal Accidents*).
- **(C)** Features that mark likely nesting sites: interfaces between subsystems from different suppliers; mode changes; features present but unused; component substitutions; exposure to weather or contamination; update paths; handoffs between people, or between a person and an AI.
- **[Q]** Do emerging technologies (AI systems, large data centers, quantum and photonic computing) add new habitats, or new species in the old ones? **(C)** AI adds at least one new feature at layers 2 and 5: output that reads as authoritative whether or not it is right.

## 4.2 Separating observation, cause, condition, consequence and responsibility

**[E]** These five must be kept apart. **(C)** Each gets its own column in an investigation record, and only the middle two appear on the fishbone.

| Element | Question | Trailer-light example |
|---|---|---|
| Observation and evidence | What happened? | "Left trailer light out," then "right trailer light out," then "trailer disconnected," with no trailer attached; repeated on wet, muddy roads |
| Causal factor | What mechanism produced it? | **[H]** Moisture at the capped, unused connector or module changing what the monitoring circuit sees |
| Contributing condition | What allowed or hid it? | Possible, to investigate: connector exposed to road spray; monitoring logic that assumes a trailer; a message that can only be cleared with OK |
| Consequence | What did the user experience? | Low eKarma (Section 3) |
| Responsibility and accountability | Who set or maintained the conditions, and who answers for them? | Not assigned here; see the ethics chapter |

- **(C)** A causal factor is a mechanism that directly produced the discrepancy. A contributing condition made it possible, more likely or harder to detect without being the mechanism. **[Q]** The line will blur in practice.
- **[E]** The user's own causal theory is data, not a finding.
- **[E]** Consequences and blame never appear on the fishbone.

## 4.3 The Ultimate Ishikawa: "The Usual Suspects"

**Review of the original categories (C).** Design (including soft- and wetware), Hardware, Natural causes, Components, Circuits, Environment, Supply, EMC.

- Hardware, Components and Circuits are levels of one thing, not peers.
- Natural causes and Environment overlap.
- EMC is a mechanism and also a specialty; it may deserve its own bone.
- Software, firmware and data have no branch of their own.
- "Wetware" folds users, maintainers and organizations into Design.
- Missing: interfaces and integration, documentation and training, maintenance and updates, data.

**Proposal: a faceted taxonomy, with the fishbone as one view of it (C).** Each cause is a record with three facets:

1. **Kind** of cause: the bone it sits on.
2. **Origin time**: top half (the condition entered the system before deployment) or bottom half (after), plus the stage.
3. **Layer**: the habitat where it acts (4.1).

Overlap is handled by tagging, not by forcing each cause into a single home. **[Q]** Is a table-first approach acceptable alongside the printed diagram?

| Bone | Typical second-level branches |
|---|---|
| 1. Design and specification | Requirements, architecture, interface and human-factors decisions, assumptions about users and environments |
| 2. Software, firmware and data | Code, configuration, updates, models and training data |
| 3. Hardware and components | Parts, circuits, connectors, batteries, aging |
| 4. Supply and manufacturing | Sourcing, substitution and second sources, assembly, quality control |
| 5. Physical environment | Weather, moisture, temperature, vibration, contamination, wildlife and other natural causes |
| 6. Electromagnetic and signal | EMC, noise, grounding, timing and synchronization |
| 7. Integration and interaction | Interfaces, communications, modes, interoperability, interactions among otherwise working parts |
| 8. People and organization | Users, operators, maintainers, training, documentation, processes, incentives, oversight |

- **[E]** The printed version has no more than three levels. **[H]** The full taxonomy is maintained to as many as six levels in the table, or in an interactive version later.
- **[E]** The diagram is a thought-provoking, necessarily incomplete representation, not a navigation map for any one case. **(C)** Its practical use is as a prompt list for investigators.
- **[Q]** **Deliberate causes.** Dave's position is that deliberate malfeasance (for example the Volkswagen emissions defeat devices) can be a poltertron, because owners expect compliance with the intent of the law as well as the test. Related cases include malware, spyware and dark patterns. **(C)** Rather than a single new bone, add an **Intent** facet (unintentional; known and tolerated; deliberate) that cuts across all bones, with a marker in the printed diagram. Decision pending, including scope for harms delivered through a working platform (catfishing, spam, deepfakes, misinformation).

## 4.4 Temporal organization

- **[E]** Top half, before deployment: conception and requirements; architecture and design; hardware and software development; component selection and sourcing; manufacturing and assembly; testing and validation; installation and commissioning. Bottom half, after deployment: normal operation; user interaction; environmental exposure; maintenance and repair; updates; modifications and integration; aging and obsolescence; retirement and disposal.
- **[E]** Causes can cross the boundary: a design decision made years earlier may produce an event in operation.
- **(C)** Rule: a cause is placed by when the condition *entered* the system (origin time), not when it showed itself. Updates, repairs and modifications after deployment introduce new conditions and belong in the bottom half.
- **[E]** Four times to distinguish: when the causal condition originated, when the event occurred, when it was experienced, and when its consequences became apparent. **(C)** The intervals are useful measures: latency, detection delay and consequence delay.

**Where Time belongs as a causal dimension (C):**

- *Time-driven mechanisms* (aging and wear, drift, thermal and mechanical cycling, accumulating small errors, changing operating conditions, obsolescence) are filed on the bone of the thing that changes, with a clock marker.
- *Timing and synchronization* faults go under Electromagnetic and signal, or Integration and interaction.
- *Recurrence, intermittency and delayed consequences* describe the pattern of a case, not a cause. They belong in the investigation record and in Section 3.
- **[Q]** A second view could draw the spine as a timeline, perhaps in an interactive version.

## 4.5 Crossing abstraction boundaries

- **[E]** Boundaries to track: hardware/software; component/system; device/infrastructure; local/global; technical/organizational; human/machine; design/operation; expected/experienced.
- **(C)** Three ways to represent interactions, used together: (1) **boundary tags** on each cause; (2) **links between bones** in the diagram for the few interactions that matter in print; (3) **a causal graph per case**, with factors and conditions as nodes and arrows meaning "led to," "allowed" or "hid." The fishbone is the catalog; the graph is the case.
- **[Q]** Notation and tooling. Related methods to position against, not replace: Reason's Swiss cheese model and Leveson's STAMP/CAST analysis.

## 4.6 Worked examples

See `cases/` for fuller records: case 001 (trailer lights), case 002 (CompuEdit/CompuStor) and case 003 (AI-assisted intelligence report).

## 4.7 Limitations and risks

- A fishbone suggests causes that branch in one direction; real causes interact and feed back. That is why the case graph is needed.
- Completeness is unreachable. The test is whether the framework surfaces causes investigators would otherwise miss. **[Q]** Validate it on documented cases (Therac-25 and Challenger, for example) and compare with existing methods.
- Classification is subjective and open to hindsight bias. An independent-rater exercise applies here.
- Outsiders rarely see design documents or test records, so most outside investigations produce hypotheses, not findings.
- Novelty is limited: Ishikawa diagrams, 5 Whys, FMEA, the Swiss cheese model and STAMP all exist. The distinctive parts are the user-experience entry point, the origin-time rule and the faceted taxonomy.
- Responsibility, and the risks of reporting up an organization, belong to the ethics chapter.
- AI systems may need branches we cannot yet foresee.

## 4.8 Decisions needed

1. Is the table-first, faceted approach acceptable?
2. Do we place causes in the top or bottom half by origin time?
3. Do we accept the eight revised bones, with Time as a marker and not a bone?
4. How do we treat deliberate causes (Intent facet or a dedicated branch)?
