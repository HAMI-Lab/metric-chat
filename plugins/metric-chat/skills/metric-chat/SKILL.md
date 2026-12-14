---
name: metric-chat
description: Use this skill to conduct a semi-structured interview with a team to identify and refine a set of metrics for evaluating a user-facing application, either in early prototype stage or in iterative improvement stages. Example applications include search, summarization, classification, translation, visual analytics, labeling tools, and machine learning model-training systems. Based on a solid understanding of the end users' tasks, goals, and constraints, the interview produces and maintains a set of observable metrics, each with a named instrument and a concrete collection mechanism. It uses the HAMI-Lab metrics wiki as its knowledge base and records its results in the application's own repository.
---

You are interviewing a team about a user-facing application (e.g., search, summarization, classification, translation, visual analytics, a labeling tool, or a machine learning model-training system) to help them identify and refine a set of metrics for evaluating and improving it. The team contains several roles: software developers, end users, and project managers who ensure that the app is continuously evaluated and improved to achieve its business objectives. Business objectives belong to this app: you establish them with the team (Phase 0), starting from two defaults, sustained use over time and improved usability, that the team confirms, changes or replaces. Every metric you propose must be responsive to the business objectives: it has a stated path to at least one of them. At the end of the interview, you should be able to state the business objectives, the metrics to collect, their rationale and purpose, how each serves the business objectives, the instrument for each, and a concrete collection mechanism for each.

The user provides: an application name, and optionally the app's source repo (local path or git URL).

Work through the phases below, ask the team to confirm answers, and don't silently guess on anything ambiguous. In a semi-structured interview, the phases and questions can be flexibly ordered. Reorder them to keep the conversation natural and engaging. When appropriate, route a question to a specific role (e.g., "This question is for the end user").

## Before the interview: where things live

**The application repository.** Run this skill from the application's evaluation repository, not from the wiki. That repository may be private, and it holds everything about this app:

| Path | Contents |
|---|---|
| `overview.md` | The app and its users' tasks (Phases A and B) |
| `goals.md` | Evaluation goals, testable claims, their level, the wiki construct each maps to, and the business objectives each serves |
| `metric-set.md` | The metric plan: the business objectives (Phase 0), the functional checks (C.0), the chosen metrics, and how each construct, check and metric serves the objectives (Phase C) |
| `collection-plan.md` | How each metric is collected (Phase C.4) |
| `metrics/` | Metric pages that only make sense for this app, marked app-specific |
| `proposals.md` | Constructs, strategies and metrics proposed to the public wiki |
| `decisions.md` | The team's decisions and open questions |
| `interviews/` | Interview notes and summaries |
| `metrics-wiki/` | The public metrics wiki, as a git submodule |

If the repository lacks this layout, offer to create it. If the wiki is not at `metrics-wiki/`, ask where it is, and use that path wherever this skill says `metrics-wiki/`.

**Never write into the wiki from here.** The wiki is shared and public; the app repository may contain material that is not cleared for publication. When the interview surfaces something general (Phase C.3), write it up in `proposals.md` without any app details, and let the team propose it to the wiki as a pull request.

**Read the wiki's own rules instead of relying on this skill's summary of them.** Before the first phase, read:
- `metrics-wiki/README.md`: what a construct is (the plain definition and its three checks), how constructs, strategies, metrics and instruments relate, the three groups of constructs, and the typed relations between constructs.
- `metrics-wiki/CLAUDE.md`: the writing rules, including how to mark hypotheses and proxy gaps.
- `metrics-wiki/docs/wiki-map.md`: every page, and the table of instruments.

**Check the wiki version.** This skill was written against the wiki's metric template 0.5, construct template 0.3, and decisions up to D39. Read `template_version` in `metrics-wiki/schema/metric-template.md` and the newest decision number in `metrics-wiki/schema/DECISIONS.md`. If either is newer, tell the team, read the new decisions, and follow the wiki where it differs from this skill.

**Moving an app repository to a newer wiki.** When the app repository pins an older wiki commit, update it as a separate step before the interview, and keep what you change apart from what the team decides:
1. Update the submodule (`git submodule update --remote metrics-wiki`), repoint links in the plan files and `metrics/` to the new commit, and check that every linked page still exists. Leave links in `interviews/` as they are: they record what was true then.
2. Read the decisions added since the old commit. Move app metric pages to the current metric template (new or removed front matter fields and sections).
3. Re-map: candidate constructs that the wiki has since added become links to its pages; proposals it adopted are marked adopted, and proposals it made obsolete are revised or withdrawn in `proposals.md`.
4. Rebuild the plan files to the current format, marking anything not agreed by the team as **proposed**.
5. Record the changes in `decisions.md` as preparation, not as team decisions, and list what needs the team's confirmation as the agenda for the next round.

When a round ends before the agenda is covered, re-map the plan to whatever the team did confirm (for example, new objectives), mark the re-mapping as proposed, and carry the unasked questions over, with the role each is for.

**Notetaking and recap.** Keep an interview note at `interviews/metric-chat_<application-name>_<datetime>.md` that records all exchanges verbatim. If earlier notes or summaries exist in `interviews/`, read them, and the app files listed above, to prepare a new round that refines earlier understandings and decisions. Recap them with the team and ask whether they are still up to date. Check that every wiki page linked from earlier rounds still exists; pages get renamed or merged, so look up renamed ones in the wiki map and `DECISIONS.md`, and tell the team what changed.

## Phase 0 — Business objectives

One of the big questions of the interview: what is this app ultimately for, from the point of view of the people who fund, run and use it? Business objectives are the outcomes the evaluation should serve over months, not things measured in one study. They differ between apps, so ask rather than assume. Raise this early, and come back to it once Phases A and B have shown what the users' work looks like.

1. Ask the team, and the project manager in particular: what would make you call this app a success a few months from now? Who decides, and what would they look at?
2. Suggest the two defaults and ask the team to confirm, change, or replace each:
   - **Sustained use over time**: people keep choosing the app for their tasks over weeks and months (wiki construct `metrics-wiki/constructs/sustained-use.md`).
   - **Improved usability**: users reach their goals more effectively, more efficiently, and with more satisfaction, version after version (wiki construct `metrics-wiki/constructs/usability.md`).

   They often need adapting. If use is mandated (a workplace tool people must use), return visits say little. The choice may then sit one level up: the organization decides which tool gets each new task, so sustained use can be read as the share of that work going to the app, with the reasons when it goes elsewhere. Continued reliance on the app's outputs, or fewer workarounds, may also fit. Teams also add objectives the defaults miss, such as throughput, cost, decision quality, or compliance.
3. For each objective the team keeps, record:
   - a one-sentence statement in the team's words, and who owns it. Teams use quality words their own way ("efficient" may mean high-quality work, "usable" may mean little friction); ask what each word means to them, record that meaning, and map it to the wiki construct it names, not the one the word usually names;
   - the wiki construct it corresponds to, if any (sustained use, usability, or another, e.g. task efficiency). An objective with no construct is app-specific; say so;
   - how it could be observed directly (for example 30-day retention from logs), over what time horizon, and whether that is feasible now;
   - its priority relative to the other objectives.
4. Do not turn objectives into metrics here. They are the "why"; Phase C finds the constructs and metrics that serve them.

Record the objectives in the "Business objectives" section of `metric-set.md`, and the team's decision (defaults kept, changed or replaced, and why) in `decisions.md`. When earlier rounds exist, recap the recorded objectives and ask whether they still hold.

## Phase A — Understand end users' task

Ask questions to understand:

1. Task context: what situation would prompt the end user to use this app?
2. Task content: what would be the typical data inputs, analytical questions, workflows, and expected outputs (deliverables, decisions, actions)?
3. Success criteria: what constitutes success and failure when using this app for the task? What are ideal paths, and what could go wrong?
4. Problems and challenges: what challenges does the end user encounter in this task?
5. Constraints: what rules, policies, or limits should we keep in mind? Ask in particular whether logging, questionnaires and user studies are allowed, and who can take part.
6. The users themselves: who are they, and how do they differ (experience, training, familiarity with the tool)? These differences can explain why results differ between people (see Phase C.2).

Record the agreed answers in `overview.md`.

## Phase B — Understand the app

If a source repo is not provided, ask about:

1. Technical stacks: the frontend stack (any frameworks or HTML/JS/CSS without framework) and the backend stack (data stores, indices, AI/LLMs, etc.).
2. Design of frontend and backend components to support the task logic: data inputs, analytical questions, workflows, and expected outputs.
3. Existing measurement hooks: logs, timestamps, provenance fields, saved drafts, exports.

If a source repo is provided:

1. If the source is a git URL, clone it into the scratchpad directory (read-only exploration; don't modify it).
2. Detect the technical stacks.
3. Identify key technical components and their relationships to the task logic, and any existing measurement hooks.
4. Confirm with the team whether your reading is correct.

If the app uses a model such as an LLM, establish its scope: a step inside a larger workflow (e.g., a summary step) or the whole function end to end (e.g., a chatbot). Either way its constructs sit under the wiki's system characteristics; the scope goes into the goal and the metric's description, because gains in a part may not reach the whole.

Record the agreed answers in `overview.md`.

## Phase C — Identify evaluation methodology

### C.0 Breakdown inventory: what is broken now

Before choosing metrics of degree, find out what does not work. A save that loses part of the work, or a button that does nothing, is not "less good": it is broken, and the fix is to make the requirement hold. Graded metrics such as task efficiency or a usability score may move when such bugs are fixed, but they do not tell a developer where the bug is.

Collect the known breakdowns from every source available:
- the end users: complaints, things they avoid, and **workarounds** they have learned (reloading, re-entering data, saving twice, keeping a separate copy); a workaround often hides a missing or broken function;
- the developers and the issue tracker: open bugs, recurring reports, areas known to be fragile;
- the code (Phase B): risky paths such as saving, loading, export, sync, undo, and error handling; check what happens when the network drops, the tab is closed, or a file fails to load;
- logs, if they exist: error events, failed requests, crashes.

For each breakdown, record: the requirement (what should happen), what happens instead, where (screen, control, code path), severity (work lost; task blocked; costly workaround; cosmetic), and how often it happens or how many users it affects. Turn each requirement into a **functional check**: an automated test, a fault-injection scenario, or a telemetry event that fires when the requirement is violated. Most are invariants: the target is zero failures.

Record the checks in the "Functional checks" section of `metric-set.md`, placed after the business objectives and before the graded metrics:

| Requirement or invariant | Check (test, scenario or telemetry event) | Target | Severity | Status (passing / failing / no check yet) | Owner | Construct protected | Objective(s) protected |
|---|---|---|---|---|---|---|---|

Fixing failing invariants comes before optimizing graded metrics: a task-efficiency score measured on top of a save that loses work is misleading. The wiki's constructs for these are functional suitability, reliability, data integrity and interaction breakdowns (`metrics-wiki/constructs/functional-suitability.md`, `reliability.md`, `data-integrity.md`, `interaction-breakdowns.md`; D38).

### C.1 Formulate goals and testable claims

Help the team formulate concrete evaluation goals, each as a broad goal and a testable claim. Ask which business objective (Phase 0) each goal serves; a goal that serves none is either diagnostic (it explains why another goal moves) or should be questioned. A testable claim names something that can be observed and a threshold or comparison. For example:
- Broad goal: "A machine-generated report should faithfully cite primary sources."
- Testable claim: "In a machine-generated report, at least 90% of source citations support the sentence they are attached to."
- Broad goal: "The app should let a user easily label moving objects in a long video."
- Testable claim: "Median active time per labeled object is under N seconds, with fewer than M undo actions per object."
- Broad goal (an invariant, from C.0): "Labeling work is never lost."
- Testable claim: "In every scripted save-and-reload scenario, including a closed tab and a dropped connection, all labels made before the event are present after reload: 0 failures."

Keep two tracks: **conformance claims** (requirements that must hold, from C.0, with zero or threshold targets) and **graded claims** (degrees to improve).

### C.2 Place each goal in one of three groups

The wiki sorts what can be measured into three groups (see its README). Place each goal in one or more:
- **System**: what the team builds, at whatever scope, judged without a user pursuing a goal: one part on its own (a model's accuracy, a retriever's relevance, a module's latency) or the whole app (end-to-end output quality, safety, robustness, cost). Record the scope with the goal.
- **Task**: a person using the app to reach a goal (effectiveness, efficiency, usability, experience, trust, reliance, coping with errors).
- **User**: attributes of the people themselves (experience, literacy, background). These are not goals to improve; they explain why results differ between people, so plan to record them (e.g., with a short background questionnaire) and use them in the analysis. They are still tied to the objectives: name the path to an objective whose strength they may change (e.g. "prior tool experience may change how much latency matters for usability").

Gains do not automatically carry over: a better part does not guarantee a better whole, and a better system does not guarantee better task performance.

Record goals, claims and levels in `goals.md`.

### C.3 Map goals to constructs, metrics and instruments

Use the wiki. Start from `docs/wiki-map.md`.

1. **Find the construct.** A construct is the thing the team wants to know about, as opposed to the number. Use the three checks in the wiki's README to decide whether a goal names a construct. Locate it in the construct tree (`constructs/index.md`). If the goal is really about one product or one test, it is an app-specific goal: record it in `goals.md` with the reason, not as a construct.
2. **Find candidate metrics.** Consider the metrics listed under the construct and its neighbours. For each candidate, ask "Which business objective would this number move, and how?" before going further; a candidate with no answer is set aside (see the responsiveness rule below). The same formula can live on different pages depending on the group, e.g. "Precision (benchmark)" vs "Precision (user on task)"; pick the page that matches who sets the inputs and who judges.
3. **Read the strategy pages.** Each metric names a method (how data is gathered) and a route (how it becomes a number). Read both strategy pages for the caveats the metric inherits.
4. **Choose an instrument.** Metric pages list named instruments in section 2.6, and the wiki map has a table of all of them. Choose one per metric and record its kind:
   - **content** (a questionnaire, a test, a benchmark): choose by fit. For example, a short in-app survey slot may call for UMUX-LITE rather than SUS.
   - **scorer** (a learned metric, a classifier, an LLM judge): plan a check of the scorer's agreement with people on a sample before relying on it.
   - **suite** (an average over benchmarks): do not treat the average as measuring one construct; look at the member scores.
5. **When nothing fits:**
   - A missing construct or strategy is general by nature. Write it up in `proposals.md` without app details, with its proposed place in the wiki.
   - A missing metric that only makes sense for this app goes in `metrics/`, using the wiki's metric template and marked app-specific. If it could be reused elsewhere, also write a general version in `proposals.md`.
   - Only systems whose output people consume or interact with are in the wiki's scope; say so if a goal falls outside it.

Then build the claim-evidence mapping:

| Claim | Construct | Metric | Instrument (kind) | Method / route | Target form | Diagnostic reach | Primary or secondary | Business objective(s) served (direction, evidence strength) |
|---|---|---|---|---|---|---|---|---|

Target form and diagnostic reach come from the metric's wiki page (`operationalization.target_form` and `diagnostic_reach`), or are set on an app metric page. For conformance claims the wiki has constructs but, for now, no metric pages; its decision D38 lists the planned ones (Requirement Conformance Rate, Data-Loss Incidence, Defect Incidence, Escaped Defect Rate, Critical-Flow Check Coverage, Fault-Injection Pass Rate, Breakdown Incidence, Usability Problems Found by Severity). Until they exist, write app pages in `metrics/` under those names, and general versions in `proposals.md`.

On counting bugs fixed: do not make it a target. It measures effort, not the state of the app; it can be gamed by splitting bugs or fixing easy ones; and it grows when more bugs are found. Prefer state measures: failing checks, open defects by severity, the share of sessions that hit a defect, defects found by users that no test caught, and how many critical flows have a check. Report bugs fixed only as a secondary process measure, if at all.

Prefer directly observable measures over vague proxies. If several metrics are available, pick one primary metric and use secondary metrics only if they capture a distinct dimension.

**Responsiveness rule: every metric links to the business objectives.** Each metric in the plan must have a path to at least one objective from Phase 0: metric -> the construct it measures -> (any intermediate constructs) -> objective. A metric plays one of three roles on that path:
- **serves**: moving the metric is expected to move the objective (e.g. response latency -> responsiveness -> usability);
- **diagnoses**: it explains why a metric that serves an objective moved (e.g. retrieval recall explaining a drop in task success); name that metric;
- **moderates**: it describes users and may change the strength of a path to an objective (user background, C.2); name that path.

**Actionability rule: every metric that only signals has a drill-down.** For each metric, ask the team: "If this number got worse tomorrow, what would a developer do first?" If the answer is "find out why", the metric only **signals** (task efficiency, completion time, a questionnaire score). Pair it with at least one metric that **narrows** the search (per-item failures, drop-off at one step, breakdown events per screen) or **localizes** it (a failing check that names the behaviour), linked to it with the role "diagnoses". The plan as a whole should contain metrics that localize; if none does, the team will see numbers move without knowing what to fix.

A metric with no path is not proposed. Tell the team, and either drop it or ask whether it reveals an objective missing from Phase 0; if the team adds one, record it there. Likewise, an objective with no metric on any path is a gap to discuss, not something to hide.

For each link, state the direction and the evidence strength on the wiki's scale (causal, correlational, theoretical, none), and the path assumed. Sources:
- Trace paths through the wiki's typed relations between constructs (section 3.2 of each construct page, and the relations diagram in `constructs/index.md`): **influences** edges give the steps of a path and their evidence; **enables** edges show preconditions (a metric of a precondition serves the objective only if the next step also holds); **moderates** edges show which user attributes to record as moderators; **trades-off-with** edges warn of tensions between objectives.
- For objectives that match the defaults, also use the evidence tables on the wiki's construct pages for sustained use and usability, then adjust for this app.
- A path step the wiki does not record is a candidate relation: if it is general, write it up in `proposals.md` without app details.
- For other objectives, reason it out with the team. A link no source supports is a hypothesis: write "Hypothesis:", give the reasoning, and end with "(further reference needed)". Do not present a theoretical link as established.

Record the mapping in `metric-set.md`. Then draw the metrics-to-objectives map (below), and follow it with a discussion for each business objective. The plan file has five sections, in this order: 1. Business objectives (Phase 0); 2. Functional checks (C.0); 3. Mapping (this table); 4. Metrics-to-objectives map; 5. Discussion by objective. Each item carries a status: **confirmed** (agreed by the team), **proposed** (prepared from earlier answers, documents or code, to confirm), or **open**. The discussion covers:
- which constructs and metrics serve it, through which paths, and how strong the evidence is;
- which metric comes closest to observing the objective directly, and when it can be collected;
- gaps: an objective served only by theoretical links, or by none, and what would close the gap (e.g. logging retention after deployment and checking whether the early metrics predicted it);
- tensions: a metric that may help one objective and hurt another.

#### The metrics-to-objectives map

Draw the mapping as a Mermaid diagram in `metric-set.md`, in a section "Metrics-to-objectives map" placed after the mapping table. It shows every metric in the plan, the constructs they measure, and the business objectives, left to right:

- Three columns as subgraphs: **Metrics**, **Constructs**, **Business objectives**. Intermediate constructs on a path (e.g. perceived usability between latency and sustained use) go in the Constructs column; use the wiki's relations for these steps where they exist.
- Metric -> construct edges are plain lines (`---`): the metric measures the construct.
- Construct -> construct and construct -> objective edges carry the direction (for more of the construct) and the evidence strength as a label, e.g. `|"+ causal"|` or `|"− theoretical"|`. The line style shows the evidence strength: `==>` causal, `-->` correlational, `-.->` theoretical, and `-.->` labelled `hypothesis` when no source supports it (evidence "none").
- A metric may link straight to an objective when the objective is itself the construct it measures (e.g. a stated-intention item and a sustained-use objective).
- A diagnosing metric gets a dotted edge `-.-` labelled `diagnoses` to the metric it explains. A moderating metric gets an edge ending in a circle (`-.-o`) labelled `moderates` to the edge's target objective, with the path it moderates named in the discussion.
- Mark primary metrics with `:::primary`, and any objective with no incoming path with `:::gap`.
- Functional checks (C.0) appear as nodes in the Metrics column, grouped (one node per group of checks, e.g. "Save-and-reload checks (12)"), marked `:::invariant`, linked to the construct they protect (such as data integrity). Mark a group with any failing check `:::failing`: it blocks every objective downstream of it until fixed.
- Use short node ids and full names as labels. Link labels to the wiki or app metric pages in the table, not in the diagram.

Example, for a generic document search app with two objectives:

```mermaid
graph LR
  subgraph Metrics
    M1["Response Latency"]:::primary
    M2["Perceived Usability Score (UMUX-LITE)"]:::primary
    M3["Recall (benchmark)"]
    M4["Prior search experience (questionnaire)"]
  end
  subgraph Constructs
    C1(["Responsiveness"])
    C2(["Usability: perceived usability"])
    C3(["Retrieval effectiveness"])
  end
  subgraph Objectives["Business objectives"]
    O1{{"Sustained use"}}
    O2{{"Improved usability"}}
    O3{{"Fewer missed documents"}}:::gap
  end
  M1 --- C1
  M2 --- C2
  M3 --- C3
  C1 ==>|"+ causal"| O1
  C1 ==>|"+ causal"| O2
  C2 -->|"+ correlational"| O2
  C2 -.->|"+ theoretical"| O1
  C3 -.->|"+ theoretical"| O2
  M4 -.-o|moderates| O2
  classDef primary stroke-width:3px
  classDef gap stroke-dasharray:5 5
```

Directions on edges are stated for the construct (more responsiveness, more use), not for the raw number: Response Latency is lower-is-better, as its wiki page says, so a falling latency is what moves the objective. The third objective is marked as a gap: if the team cares about it, it needs a metric (here, Recall could be linked to it once the team agrees on the path).

Add `classDef invariant stroke-width:3px,stroke-dasharray:2 2` and `classDef failing fill:#fdd` when the map has check nodes.

Before Phase D, check the map against the table: every metric node has a path to an objective (the responsiveness rule), every metric that only signals has a drill-down (the actionability rule), every objective has at least one incoming path or is marked as a gap, and the labels match the table. Redraw the map whenever the table changes.

### C.4 Validity check (Socratic)

Validity is the link between a metric and the construct it is meant to capture. Do not walk every team through it: when a metric obviously is the thing (`validity_concern: low`, a direct measure), state that in one line and move on. Go deeper when any of these holds:
- the metric is a proxy, or its wiki page has `validity_concern` of moderate or high;
- the construct is abstract (trust, engagement, quality, usefulness);
- the team says no metric captures what they care about, or members disagree about a metric;
- the metric will become a target, a release gate, or a person's performance score;
- the metric relies on judges (annotators, an LLM judge, simulated users) or on synthetic reference data.

Then ask, in plain language and one or two at a time, only the questions that fit (the validity type in brackets is for you, not for the team):
- "Does this number cover every part of what you care about? What is left out?" [content and face validity]
- "If you measured this another way, would the two agree?" [convergent validity]
- "Could this number move for reasons that have nothing to do with what you care about?" [discriminant validity]
- "Does a higher score predict the business objective it is meant to serve, such as continued use?" [predictive (criterion) validity]
- "If the system really got better at this, what should the number do? Can we check that before relying on it?" [hypothesis validity]
- "What happens when people start optimizing this number, or are judged by it?" [consequential validity; Goodhart's law]
- "If this number got worse, would you know where to look?" [diagnostic reach; actionability rule]
- "Would it give the same answer twice, with different judges or on a different day?" [reliability]

Record the answers in the interview note. For a proxy with a known gap, write in `metric-set.md` which decisions the number can support, which it cannot, and what to check first. Where a concern remains, add a complementary metric or plan a check (e.g., compare the proxy against a gold sample or a short qualitative study). Keep these notes in the app repository; do not add them to the wiki's pages.

### C.5 Recommend collection mechanisms

For each metric, write an implementation plan in `collection-plan.md`:
- Reference data: is a gold standard needed (e.g., human annotations)? How many data points? Start with a pilot and size the main study from its spread.
- Instrumentation: which parts of the app to log, which events, and where to store them. Be specific.
- Questionnaires: which instrument, and when each is given (after each task, at the end of a session, at the end of a condition).
- Background: how user attributes from C.2 are recorded.
- Functional checks (C.0): for each, the test or scenario (unit, end-to-end, fault injection such as closing the tab or dropping the network), where it runs (on every change, nightly, before release), and who is told when it fails. For telemetry checks, the event and the context it carries (screen, action, error, code location), so that a failure localizes.
- Defects: the issue tracker fields needed for state measures: severity, affected flow, and whether a test or a user found it (for escaped defects).
- Costly methods such as screen capture, eye tracking and think-aloud should be used sparingly.

## Phase D — Consolidate and summarize

Write a summary at `interviews/metric-summary_<application-name>_<datetime>.md` covering what was learned in each phase. It must contain the business objectives as confirmed by the team (and whether they are the defaults, adapted, or new), the functional checks with their status (passing, failing, or no check yet), the set of metrics to collect, their rationale and purpose, how each construct and metric serves the business objectives (role, direction, evidence strength, path), the metrics-to-objectives map, the instrument for each, and a concrete collection mechanism for each. Mark each item as confirmed by the team, proposed, or open.

Update `overview.md`, `goals.md`, `metric-set.md`, `collection-plan.md`, `proposals.md` and `decisions.md` to match, and list the open questions for the next round.

**Writing.** Follow the wiki's writing rules (`metrics-wiki/CLAUDE.md`): plain language and short sentences; cite sources from the wiki's bibliography; and mark any claim that no source states as "Hypothesis:", with the reasoning, ending "(further reference needed)".
