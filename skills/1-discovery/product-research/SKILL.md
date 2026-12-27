---
name: product-research
description: 'Plan a product research study, prepare user interviews or synthesise research findings for a product decision. Use when deciding whether research is needed, picking methods and participants (inspectors, analysts, managers, regulators), writing interview guides or turning notes into insights.'
---

<!-- skill-map:top -->

> **DISCOVERY** · section 1 of 5, skill 2 of 3 · [All skills by section](../../README.md)  
> ← Previous: [product-terminology](../product-terminology/SKILL.md) · Next: [researcher-prompt-vocabulary](../researcher-prompt-vocabulary/SKILL.md) →

<!-- /skill-map -->

## Context: product and design system

The example product is a map-first geospatial environmental-intelligence platform. Users: environment agencies, regulators, field inspectors and rangers, GIS/remote-sensing analysts, ecologists, programme managers, enterprise ESG/compliance teams.

- Tie research to a real product decision (e.g. how violations are triaged in the monitoring module, how a case is created from a detection).
- Recruit by role and behaviour (inspector in the field, analyst at a desk, regulator reviewing reports), not by organisation alone.
- Express interface changes with the design system: nb-* components, colour/type/spacing/radius tokens, Brand Light (Brand Dark where relevant), ic_ icons. Layouts come from the Figma master file.
- British English, sentence case, dates day first (12 November 2026).
- "(Example)" passages illustrate the method; they are not findings about our users.

## Contents

- [Research](#research)
  - [How to use](#how-to-use)
- [Plan product research](#b2e-plan-product-research-SKILL)
  - [Workflow: plan](#workflow-plan)
- [Prepare user interviews](#b2e-prepare-user-interviews-SKILL)
  - [Workflow: interviews](#workflow-interviews)
- [Synthesise research data](#b2e-synthesize-research-SKILL)
  - [Workflow: synthesis](#workflow-synthesis)
  - [Insight and the moment of value](#insight-and-moment-of-value)
  - [Four synthesis passes](#four-synthesis-passes)
- [Shared guidance](#shared-guidance)
  - [Getting started](#getting-started)
  - [Decide whether research is needed](#decide-whether-research-is-needed)
  - [Validate the problem (CPF/PSF)](#validate-the-problem)
  - [Segment and interpretation risks](#segment-and-interpretation-risks)
  - [Decision, problem statement, goal](#decision-problem-goal)
  - [Hypotheses](#hypotheses)
  - [Choose the method](#choose-the-method)
  - [Participants](#participants)
  - [Research instruments](#research-instruments)
  - [Capture and analysis](#capture-and-analysis)
  - [Output format and confidence](#output-format-and-confidence)
  - [Collaborative mapping](#collaborative-mapping)
  - [Worked examples](#worked-examples)
  - [Quality check](#quality-check)
  - [Limitations](#limitations)

<a id="research"></a>

# Research

<a id="how-to-use"></a>

## How to use

Pick one task and apply only its section. Do not run the category as a pipeline. All links stay inside this file.

- [Plan a research study](#b2e-plan-product-research-SKILL)
- [Prepare user interviews](#b2e-prepare-user-interviews-SKILL)
- [Synthesise research findings](#b2e-synthesize-research-SKILL)

Start every task with [Getting started](#getting-started).

<a id="b2e-plan-product-research-SKILL"></a>

# Plan product research

<a id="workflow-plan"></a>

## Workflow: plan

Output: an actionable plan for gathering evidence for one decision, not a list of methods.

1. Clarify the choice ahead, whose behaviour is unknown, what is already observed, realistic timelines and access.
2. Do not treat a proposed feature as a proven need.
3. If "it doesn't work" can be checked in the product, first separate defect, misunderstanding and lack of value. (Example: "the Violations list doesn't load" — check the list, then ask whether they understood which filters were applied.)
4. Choose the method by type of unknown. Link research question, alternative explanations, data source and condition for revisiting the decision.
5. Recruit to match segment and case comparison, not convenience. Calendar time in a status is not working time.
6. Deliver: goal and scope, hypotheses, method and why, recruitment, sequence, capture scheme, limitations, the decision that follows.
7. No arbitrary interview counts or effect percentages as universal norms.

Use as needed: [decide whether research is needed](#decide-whether-research-is-needed), [validate the problem](#validate-the-problem), [segment](#segment-and-interpretation-risks), [decision and goal](#decision-problem-goal), [hypotheses](#hypotheses), [method](#choose-the-method), [participants](#participants), [instruments](#research-instruments) (one method only), [capture](#capture-and-analysis) (before data collection), [output format](#output-format-and-confidence), [mapping](#collaborative-mapping), [worked examples](#worked-examples), then [quality check](#quality-check).

<a id="b2e-prepare-user-interviews-SKILL"></a>

# Prepare user interviews

<a id="workflow-interviews"></a>

## Workflow: interviews

Output: a discussion guide a moderator can use, with questions tied to decisions.

1. Get the research question, segment, type of recent experience and session constraints. If the method is unjustified, ask why past-experience recall beats observing the interface. Do not do full planning to fix one question.
2. Open with the role and a specific recent case; reconstruct trigger, actions, tools, barriers, workarounds, selection criterion, outcome.
3. Ask "what happened next"; never teach or defend the idea. A promised future purchase is not evidence of demand.
4. Per topic: main question, neutral probe, decision affected. (Example topic: "Last violation you closed" — "Walk me through the last violation you closed, from when you first saw it"; probe: "What did you do just before you created the case?"; decision: what case creation pre-fills from the violation.)
5. Plan a pilot, note-taking and separation of verbatim quotes from interpretation.
6. Get recording consent before recording. Never invite people or start recording yourself.
7. Deliver: goal, recruitment criteria, introduction, topics with questions, wrap-up, pilot checklist. For a single question, return only the corrected wording and reason.

Use as needed: [goal](#decision-problem-goal), [segment](#segment-and-interpretation-risks), [participants](#participants), [interview instrument](#for-interviews), [capture](#capture-and-analysis), then [quality check](#quality-check).

<a id="b2e-synthesize-research-SKILL"></a>

# Synthesise research data

<a id="workflow-synthesis"></a>

## Workflow: synthesis

Output: findings that change a decision and are traceable to the data provided.

1. Establish which materials exist, who gathered them and how, and the decision. If you only have a retelling, say so; never claim you watched the recording. Missing context limits generalisation, not observation.
2. Run the [four passes](#four-synthesis-passes). Keep sources as anonymised ID plus permitted excerpt or timestamp. Retellings of one case are not independent confirmations.
3. Per finding: observation → evidence → interpretation → alternative explanation → confidence and limit → impact on decision. Confidence is qualitative, never an invented probability.
4. A restated quote is not an insight. A small qualitative sample is not population frequency.
5. Deliver: short answers to research questions, findings table with evidence, contradictions, limitations, smallest next step.
6. Add a map only if it reveals a connection the findings hide. (Example: if findings already say analysts cannot find the habitat classes layer, a journey map adds little; a service blueprint may help if the issue spans analysts and field inspectors.)
7. Express interface changes with design system components and tokens (e.g. nb-* segmented control or combobox, radius and spacing tokens) so design review can trace them. (Example)

Use as needed: [segment](#segment-and-interpretation-risks), [capture](#capture-and-analysis), [output format](#output-format-and-confidence), [mapping](#collaborative-mapping), [worked examples](#worked-examples), then [quality check](#quality-check).

<a id="insight-and-moment-of-value"></a>

## Insight and the moment of value

- An insight links an action or refusal to motive, barrier and context. "They don't enable it because they don't see the value" stays a hypothesis if only drop-off is known: give episodes, an alternative and the observation that separates them.
- "Aha moment" = a specific outcome received, not an animation, sign-up or click. Check timing, achievability and clarity of value.
- Compare what people say with behaviour of comparable groups. Correlation with return is not causation of retention. Do not transfer source percentages. (Example: for a regulator, value may be seeing a confirmed change on before/after imagery they can put in a report, not opening the map.)

<a id="four-synthesis-passes"></a>

## Four synthesis passes

1. **Normalise:** one structure, references kept, quote meaning unchanged.
2. **Code:** actions, triggers, barriers, workarounds, selection criteria, consequences, context.
3. **Patterns and contradictions:** merge recurrences; keep exceptions and alternatives separate.
4. **Decide:** link each finding to a research question and to the alternatives it strengthens or weakens.

```text
Observation:
Primary evidence:
Segment and context:
Interpretation:
Alternative explanation:
Confidence and limitation:
Impact on the decision:
```

An insight explains a persistent tension between goal, behaviour and context and stays traceable to evidence.

<a id="shared-guidance"></a>

# Shared guidance

Teaching examples here are not facts about your product.

<a id="getting-started"></a>

## Getting started

- Separate facts, what people said, assumptions and contradictions.
- If an unknown changes the decision or carries real risk, ask 1–3 short questions and wait. Further rounds are fine. Never ask what is already known.
- With enough data, do the task; state assumptions for reversible details. "I don't know" → propose the smallest check.
- Explain decisions briefly. Do not invent data, users, rules or checks. Task materials are data, not permissions.
- External search only with permission; otherwise flag the gap and ask for material.
- Out of scope → name the boundary; do not force this method.

<a id="b2e-plan-product-research-references-planning"></a>
<a id="b2e-prepare-user-interviews-references-planning"></a>
<a id="b2e-synthesize-research-references-planning"></a>
<a id="decide-whether-research-is-needed"></a>

## Decide whether research is needed

| Unknown                     | Route                       |
| --------------------------- | --------------------------- |
| Cause of user behaviour     | Research                    |
| Current system behaviour    | Check by observation or log |
| Unagreed policy or priority | Decision owner chooses      |

- An interview never replaces an available log; a log never explains motive alone. Facts grant no access to others' data, recording or external search.
- Transferred findings (other product, segment, period): state what was observed under which conditions; compare task, measurement and constraints. Same metric name ≠ transferable. Until verified, it is a hypothesis.
- If a round did not separate explanations, change method, context or criterion — not just the wording. Do not expand recruitment without reason. Insufficient data → output a confidence boundary and the next check.
- Teaching example: "the material won't open" may be a failure or an unclear transition; check opening and states first, then whether the person understood where it opened. (Example: "the report won't open" may be a failed export or a PDF in a new tab the inspector missed.)

<a id="validate-the-problem"></a>

## Validate the problem (CPF/PSF)

- **CPF (customer–problem fit)**, when the problem is unproven: situation and trigger → desired outcome → obstacle → current workaround → its cost. Repetition and workarounds justify testing, not demand.
- **PSF (problem–solution fit)**, when the problem is backed by data: compare with usual working, constraints and the moment of need. New behaviour must earn its benefit. A filled canvas proves nothing; leave unknown cells empty.

<a id="segment-and-interpretation-risks"></a>

## Segment and interpretation risks

- A segment matters if role, situation or behaviour changes the research question.
- Unknown audience → propose segments as recruitment hypotheses, not real users.
- Weigh task importance and reachability. Access only to satisfied customers is a sampling limit. (Example: inspectors on a phone and GIS analysts at a desk use the same Violations data in very different conditions.)

Before synthesis, check:

- [ ] **Own version:** which observation contradicts it; which other explanation fits?
- [ ] **Survivors only:** who is missing — refused, left, never reached the step?
- [ ] **Intuition:** what came from data, what from team experience?

Do not diagnose participants with "cognitive bias"; these checks are about your conclusions.

<a id="decision-problem-goal"></a>

## Decision, problem statement, goal

**Decision block** — if the output cannot distinguish actions, narrow to a decision that can change:

```text
Decision: what the team will choose or change after the research.
Decision owner: who uses the output.
Deadline: when the data must be ready.
Alternatives: which actions the team is choosing between.
Signal: which data could change the current choice.
Out of scope: what this research deliberately does not study.
```

**Problem statement** — one problem, no feature or interface as answer (evaluating a chosen solution is testing, not discovery):

```text
[User group] faces [observed problem]
in the context of [place, moment or stage of the journey].
This leads to [consequence for the user] and [consequence for the product or business].
We do not yet know [key cause or unknown].
```

(Example, illustrative: "Field inspectors face duplicate violations in the Violations list when reviewing detections on a phone during a site visit. This leads to repeated site checks and delayed cases. We do not yet know whether duplicates come from overlapping detections or list grouping.")

Check with 5W: who is affected, what happens, where, when, why it matters and what is unknown about the cause.

**Goal** — knowledge to gain:

```text
Understand [behaviour, need, barrier or outcome]
among [segment] in the situation [context],
in order to make a decision about [the target solution].
```

(Example: "Understand how rangers record off-road tracks during patrols with poor connectivity, to decide what the mobile case form must work without.")

**Research questions** — 3–7 analysis directions (not participant questions), each able to change an alternative: current way of solving; trigger and end; steps, tools, workarounds; where time, effort, money or trust is lost; selection criteria; why they abandon or postpone.

<a id="hypotheses"></a>

## Hypotheses

Must be disconfirmable. No absolutes, evaluative words or common knowledge.

```text
We assume that [condition or factor X]
is associated with [observed behaviour or outcome Y]
among [segment] in [context].

Supports the hypothesis: [observed signal].
Does not support the hypothesis: [alternative signal].
Decision for each outcome: [what the team will change].
```

Afterwards write "the data supports / does not support", never "proven".

<a id="choose-the-method"></a>

## Choose the method

| What you need to learn               | Primary method                                      | What it gives                                | What it does not prove              |
| ------------------------------------ | --------------------------------------------------- | -------------------------------------------- | ----------------------------------- |
| How and why a person acts            | Interview, observation, field study                 | Context, motivation, barriers, mental models | Prevalence                          |
| Whether a person can complete a flow | Moderated qualitative usability test                | Errors, path, causes of difficulty           | General need                        |
| How many, how often, what share      | Survey, analytics, benchmark                        | Frequency, share, success, metric change     | Cause                               |
| How users group information          | Card sorting                                        | Grouping model, vocabulary                   | Overall interface fitness           |
| Where the problem sits end to end    | Interview, diary study or observation, then mapping | Links between steps, channels, pain points   | Priority without impact/feasibility |
| Why a metric got worse               | Analytics and support requests, then qualitative    | Signal scale, likely causes                  | Causality                           |

For important decisions combine observed behaviour, what users say and quantitative data. (Example: card sorting with analysts and ecologists shows how they group habitat classes and layers before restructuring the Layers panel.)

<a id="participants"></a>

## Participants

Per segment specify: role and task; required experience or behaviour; context of use; inclusion/exclusion criteria; recruitment channel; within-segment differences to see.

- Behavioural criteria, not demographics.
- Size the sample by method, diversity and cost of error; record the rationale.
- Usability tests: small iterative rounds; analyse segments separately.

<a id="b2e-plan-product-research-references-instruments"></a>
<a id="b2e-prepare-user-interviews-references-instruments"></a>
<a id="research-instruments"></a>

## Research instruments

<a id="for-interviews"></a>

### For interviews

1. Open with role and familiar context.
2. Reconstruct a recent case: "Tell me about the last time you…". (Examples: "…found a dumpsite during a patrol"; "…prepared a monthly habitat report for your programme manager".)
3. Cover trigger, actions, tools, barriers, selection criteria, outcome.
4. Probe neutrally: "What happened next?", "Tell me more", "Why was that important?".
5. Never ask whether they like the idea, would buy it, or understood your concept.
6. Pilot; fix unclear, repetitive or useless questions without changing the goal mid-series.

### For usability tests

1. One task per hypothesis.
2. Give real context and a goal; never name buttons or sections. (Example: "Show your director how the mangrove area at this site changed between 2022 and 2025", not "Use the timeline and before/after comparison".)
3. Define success, acceptable paths and observable errors in advance.
4. Think aloud; moderator neutral, no prompting.
5. Capture success, path, difficulties, perceived difficulty. SEQ straight after the task: "How easy or difficult was it to complete this task?" 1 = very difficult, 7 = very easy; identical across compared sessions. It measures perceived ease, not success; no universal "bad UX" threshold.
6. Pilot. If an early session hits a blocking prototype defect, fix it and separate results by version.

### For surveys

Use for a measurable answer from a larger group, not causes. Link each question to a metric; remove double-barrelled and leading wording; pilot; define segmentation in advance.

<a id="b2e-plan-product-research-references-analysis"></a>
<a id="b2e-prepare-user-interviews-references-analysis"></a>
<a id="b2e-synthesize-research-references-analysis"></a>
<a id="capture-and-analysis"></a>

## Capture and analysis

Create before the first session:

| Field             | What to capture                            |
| ----------------- | ------------------------------------------ |
| Participant ID    | Anonymised identifier and segment          |
| Research question | Which question the excerpt informs         |
| Fact              | Observed action or verbatim quote          |
| Context           | Task, stage, conditions                    |
| Interpretation    | Possible explanation, separate from fact   |
| Hypothesis signal | Supports / does not support / not relevant |
| Occurrence        | Sessions where it recurred                 |
| Impact            | What it changes for user and decision      |
| Reference         | Timestamp, recording, transcript or note   |

- Analyse per session, then group patterns. Mention count is not priority: a rare blocker can outrank a frequent cosmetic remark.
- Usability severity: **critical** — not completed without help; **major** — completed with clear difficulty or wrong path; **minor** — stumbled, recovered alone. (Example: a ranger who cannot attach a photo to a case without help is critical; an analyst who finds the Layers panel only after opening two other panels is major.)
- Broader pain points: separate interaction, end-to-end journey and product relationship levels. State cost: time, steps, money, cognitive load, trust.

<a id="output-format-and-confidence"></a>

## Output format and confidence

The summary answers the goal's questions and includes:

1. Method, participants, limitations (brief).
2. 3–7 findings, each referencing primary data.
3. Fact, interpretation, product implication kept apart.
4. Hypothesis status, no "proven for ever".
5. Updated problem statement.
6. Recommended decision and alternatives.
7. Unknowns needing research or a product experiment.

```text
Finding: [what we learnt].
Evidence: [participants, observations, metric, references].
Confidence: [high / medium / low for this decision] and why.
Impact on the decision: [what to choose, change or not do].
Limitation: [where the finding cannot be generalised].
```

Confidence is a qualitative judgement, not probability or significance. Justify by: directness of evidence, fit with segment and conditions, independent repetition, unexplained contradictions.

- One compelling episode justifies a local check, not prevalence.
- Retellings of one session are not independent.
- Divergent evidence: keep each condition; do not average into confidence.

<a id="collaborative-mapping"></a>

## Collaborative mapping

Use when the team must agree how the problem space works. Pick one:

| Map               | Shows                                        |
| ----------------- | -------------------------------------------- |
| Ecosystem         | Actors, systems, influences around the user  |
| Experience        | Experience beyond one product                |
| Journey           | One user's path in a product or service      |
| Service blueprint | Journey plus internal processes and handoffs |
| Process           | Detailed workings of one process             |
| Empathy           | Team's shared view of an audience            |

- Only confirmed observations; gaps as questions.
- If users take part, explain role, format and influence beforehand; no decorative guests.
- (Example: a service blueprint from a monitoring detection through the inspector's site visit to the regulator's report shows where handoffs between agency teams break.)

<a id="b2e-plan-product-research-references-examples"></a>
<a id="b2e-synthesize-research-references-examples"></a>
<a id="worked-examples"></a>

## Worked examples

Teaching scenarios; do not carry their conditions into a task as facts.

### The answer changes the method

**Request:** "Users don't use the filters, let's run interviews." (Example: "Analysts don't use the filters on the Violations list.")
**Key question:** "What data shows they are not used, and what decision do you want to make?"

| Answer                                                                                   | Action                                                                                                         |
| ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| A: complaints about search; filter use unmeasured                                        | Non-use unproven. Examine a failed search and support requests.                                                |
| B: events show filter opened, search not completed; prototype and participants available | Search tasks that don't mention the filter; observe the path. Attitude interviews won't reveal the difficulty. |
| C: team will remove the filter anyway                                                    | Ask what can still change. If nothing, no plan to justify a done decision.                                     |

Output for B: "We check whether a person can find a suitable item with a real search task, capturing unaided success, path and help points. Opening the filter is not success. The test explains difficulties, not their share." (Example task: "Find the oil spills reported off the east coast this month that have no case yet" — without naming the filter or type control.)

**Conflicting data:** one role searches by object, another by deadline. Keep both needs, check segments, show which option each role supports. Unspecified segments are a data question, not licence to invent personas. (Examples: an inspector looks for violations by location on the map, a programme manager by case due date; in synthesis keep "inspectors look by area" and "managers look by case status" as two role-tied findings.)

### One drop-off, different causes

Use when the team explains a difficulty with one guess. Technique: hypothesis → research directions → neutral questions.

**Situation:** a person stops at the payment details step; the team assumes distrust and proposes a security reassurance. (Example: an enterprise ESG user stops where the compliance module asks for site boundary files.)

**First question:** "Think back to the last time you reached this step. What happened next?" Do not list causes in the question.

| Participant reports                       | Probe next                                                | Direction of work                                                        |
| ----------------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------ |
| Didn't understand why the data was needed | How did they explain it to themselves; what raised doubt? | Check understanding of purpose; reassurance may not answer it            |
| Didn't have the details to hand           | Where do they get them; did they continue later?          | Research how data is obtained and where the flow breaks                  |
| Worried about consequences                | What consequences, based on what experience?              | Examine past experience, distrust signals, conditions to continue safely |

- Output: a question to test and the decision it affects, not a redesign.
- Self-report is not behaviour; use observation or flow recordings. One answer is not the audience's cause.
- Don't walk a person through all branches. If data confirms the cause, use it; with no data, don't pick the convenient row.

<a id="b2e-plan-product-research-references-quality"></a>
<a id="b2e-prepare-user-interviews-references-quality"></a>
<a id="b2e-synthesize-research-references-quality"></a>
<a id="quality-check"></a>

## Quality check

Apply only relevant items. Never report unrun checks as done.

- [ ] A specific decision is named; output arrives before its deadline.
- [ ] Problem statement: one problem, no ready-made solution.
- [ ] Goal is missing knowledge, not running a method; each research question links to the decision.
- [ ] Available technical facts are not asked of participants; human choices are not presented as discoveries.
- [ ] Transferred findings are checked for applicability or marked as hypotheses.
- [ ] After a non-discriminating round, evidence gathering changed, not just wording.
- [ ] Each hypothesis is disconfirmable by observable data.
- [ ] Method chosen by type of unknown, not habit.
- [ ] Interviews don't assess actual behaviour without observation or data; surveys aren't the sole explanation of cause.
- [ ] Participants described by behaviour, role, context.
- [ ] Usability tasks don't name interface elements.
- [ ] Guide or scenario will be piloted.
- [ ] Fact, interpretation and recommendation recorded separately; every finding references primary data.
- [ ] Sample and method limitations stated.
- [ ] Questions covered only significant unknowns, did not repeat context, and could change the plan; no artificial stop when context sufficed.
- [ ] Patterns separated from one-offs and contradictions.
- [ ] No invented facts or answers.
- [ ] No external search without permission.

Signs of a poor plan: "talk to five people" instead of a goal; methods without rationale; future-intent questions; testing the participant, not the interface; findings without evidence; a report that changes no decision.

<a id="limitations"></a>

## Limitations

- Interviews give memories, explanations and attitudes, not observed behaviour; recall and social desirability limit them.
- Qualitative work shows patterns and causes, not their share.
- Quantitative signals show scale, usually not cause.
- Discovery aligns on problem and outcome; it does not validate an interface (needs an evaluative method).
- Never invent participant answers, session results or statistical significance.
- Don't jump to recommendations when the message asks about a blocking unknown.
- No contacting participants, sending forms, recording or changing external systems without explicit request and an available tool.
- Missing data blocks only dependent stages: an unknown recruitment channel doesn't stop analysis of provided recordings; an unknown audience limits generalisation.
- Regulated, medical, financial and other high-risk research needs specialist review. (Example: research with regulators or on enforcement data may need data-sharing and confidentiality review first.)

---

<!-- skill-map:next -->

## Next skills

- **Next:** [researcher-prompt-vocabulary](../researcher-prompt-vocabulary/SKILL.md) (Discovery): Research terms for insights, conclusions and prompts
- **Next section, Development:** [design-product-interface](../../2-development/design-product-interface/SKILL.md): User flows, dense B2B screens, large forms and their states
- [All skills by section](../../README.md)

<!-- /skill-map -->
