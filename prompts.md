# AI Prompt Playbook

Self-contained instruction principles, workflow prompts, and phase-by-phase prompt templates for AI-assisted software development. Each prompt spells out concrete check criteria directly rather than relying on external standard codes.

## 1. Core AI instruction principles

- **Required elements in every prompt**:
  1. Purpose and background
  2. Target scope (files, data, reproduction steps)
  3. Constraints (forbidden actions, scope limits, standards)
  4. Completion criteria (acceptance criteria, required tests)
  5. Verification method (commands and checks to run)
  6. Output format
  7. Uncertainty handling (do not guess—state explicitly as unconfirmed/premise or ask)
- **Strict 5-step workflow**: **Investigate → Plan → Human approval → Implement → Verify**. Send instructions in stages and obtain human confirmation before moving to the next stage.
- **Stop rule**: If the same fix approach fails twice, or repeating an instruction twice produces no improvement, stop, roll back or open a fresh session, and rewrite the prompt.

---

## 2. General workflow and handoff prompts

### Five-step development flow

1. **Step 1 — Investigate (read-only)**
   > Investigate the code and data related to `[issue/task]` and summarize the current state. Do not make any edits yet.

2. **Step 2 — Plan**
   > Propose a plan covering the fix/implementation approach, step-by-step tasks, impact scope, completion criteria, and verification methods.

3. **Step 3 — Human approval**
   *(Performed by the human: review, adjust, and approve the plan before proceeding.)*

4. **Step 4 — Implement**
   > Implement strictly according to the approved plan. If you need to deviate from the plan, stop work and report before proceeding.

5. **Step 5 — Verify**
   > Run the verification methods specified in the plan and display the exact commands executed and their results.

### Session handoff memo (resuming in a new session)

> Summarize the work so far as a handoff memo so it can be resumed in a new session:
> - Purpose and completion criteria
> - Completed work and its verification results
> - Remaining work and the next step
> - Decisions made (design judgments) with rationale, and unresolved items
> - Related files, branches, and pull requests
>
> *(Note: Do not include confidential information or secrets.)*

---

## 3. Phase-by-phase prompt templates

### 1. Planning phase

#### Structure problem and goals
> Based on the information below, organize the problem this system/service aims to solve and its target state.
> - Background: `[situation description]`
> - Stakeholders: `[stakeholders and their concerns]`
> - Output format: Use Markdown with: (1) Current problem (As-Is), (2) Target state (To-Be), (3) Target users, (4) Success metrics (KPI candidates), (5) Events stakeholders want to avoid, (6) Environmental, user, and social constraints.
>
> Where information is insufficient to judge, do not guess to fill gaps—list them in an open-questions checklist instead.

#### Comparable cases and prior art research
> Research and summarize similar systems or prior cases in comparable organizations or public industry implementations addressing the following problem.
> - Problem: `[problem description]`
> - Perspectives: Similarities, differences, technologies used, key takeaways
> - Provide verifiable public sources (document title and URL) for every case.
> - Do not include cases or figures whose source cannot be verified.
> - Output format: Table (`Case Name | Source | Similarities | Differences | Technologies | Key Takeaways`).

#### Go/no-go option comparison
> Propose multiple viable options for the problem below and organize their trade-offs.
> - Problem: `[problem description]`
> - Constraints: `[budget, timeline, tech stack, legal/regulatory constraints, etc.]`
> - Output format: Use Markdown to summarize each option’s overview, pros/cons, and rough order-of-magnitude cost.

---

### 2. Requirements definition phase

#### Requirements interview (AI asks questions)
> Requirements for `[desired capability]` are not yet finalized. Keep asking me questions until there is enough detail to draft a requirements specification.
> - Ask about 3 questions per turn, including options where applicable.
> - Be sure to confirm target users, data handled, exception handling, and out-of-scope boundaries.
> - Also confirm non-functional requirements (performance, availability, security, accessibility, operations/maintenance, migration, etc.).
> - Once questioning is complete, organize the answers into a draft specification and an unresolved-items list.

#### Create user stories
> Based on the business problem below, create the primary user stories from the user’s perspective.
> - Business problem: `[problem description]`
> - Users: `[target users’ situations, goals, and activities, including diverse users such as assistive-technology users]`
> - Format: `"As a ..., I want ..., because .... I want to avoid ...."`
> - List exception events for each user story (missing data, overdue actions, unauthorized access, etc.).
> - Where something cannot be determined from the business problem, explicitly state it as a premise.

#### Find ambiguities and contradictions
> Identify ambiguous wording, contradictions, and missing information in the requirements below:
> - Expressions open to multiple interpretations
> - Contradictions between requirements
> - Undecided exception or error handling
> - Statements difficult to verify via tests (non-testable requirements)
> - Relevant stakeholders to consult and draft questions
>
> Requirements: `[paste requirements]`

#### Create acceptance criteria
> Create acceptance criteria (conditions verified during acceptance testing) for the user story below:
> - Write as verifiable conditions in `"When ..., then ..."` format.
> - Include exception cases (invalid input, missing permissions, etc.) in addition to normal flows.
> - Explicitly mark any uncertain points as premises.
>
> User story: `[paste user story]`

---

### 3. Design phase

#### Test case design before implementation
> Before starting implementation, enumerate test cases for the specification below:
> - Normal cases
> - Input validation errors (per field)
> - Authentication / authorization errors
> - Boundary values (max length, zero, negative, empty input)
> - External dependency failures (DB connection error, timeout, etc.)
> - Concurrent execution / order-dependent processing (if applicable)
> - Malicious input (if applicable)
>
> For each test case, state the input, action, and expected result. Mark any case whose expected result cannot be determined from the specification as `To confirm`.
>
> Specification: `[describe specification]`

#### Architecture option comparison and ADR draft
> Propose and compare 2–3 architecture options that satisfy the requirements and constraints below:
> - Overview, pros/cons, operational/maintenance impact, and rough cost for each option
> - Consistent data model and API field naming, types, units, and code systems for interoperability where relevant
> - Recommended option and rationale
> - For the recommended option, draft an ADR (Architecture Decision Record: Context, Decision, Consequences)
>
> Requirements and constraints: `[describe requirements and constraints]`

#### Threat analysis checklist
> Perform a defense-in-depth threat analysis (covering prevention, detection, response, and recovery) for the system architecture below:
> - Information assets to protect and their confidentiality/sensitivity levels
> - Anticipated threats and attack paths (external attacks, insider misuse, third-party/vendor/supply-chain paths, and AI/external tool boundaries)
> - Countermeasures across prevention, detection, response, and recovery, plus residual risks
> - Audit logging and monitoring requirements needed to detect threats and investigate incidents
>
> System architecture: `[describe architecture and data flows]`

#### AI-readiness review of existing documents
> Review the document below from the standpoint of whether AI can read it accurately for design and implementation:
> - Broken or unreadable heading and table structures
> - Information conveyed solely via color/layout, or critical details trapped inside diagrams
> - Ambiguous terms, conditions, exceptions, or premises not explicitly marked as undecided
> - Presence of document ID, version, and related documents
>
> For each finding, cite the exact location and how to improve it. Do not judge the correctness of the document’s content itself.
>
> Document: `[attach or paste document]`

---

### 4. Implementation phase

#### Existing code investigation and impact analysis
> Before making `[planned change]`, investigate the relevant code. Do not edit anything yet.
> - Relevant files/functions and their responsibilities
> - Areas impacted by the change (callers, data, external connections, tests)
> - What existing tests cover and what they cannot verify
> - Clearly distinguish facts verified by opening code from assumptions
> - *(Keep read-only.)*

#### Implementation plan
> Create an implementation plan for `[desired feature/change]`. Do not implement yet.
> - Files to modify and planned changes
> - Implementation steps (broken into small units)
> - Completion criteria (acceptance criteria and tests that must pass)
> - Verification method (tests and commands to run)
> - Anticipated risks and unclear decisions

#### TDD implementation
> Write the implementation that makes the tests below pass:
> - Start with the minimal implementation.
> - Do not hardcode values for test inputs; implement generalized behavior conforming to the specification.
> - Design side effects (DB operations, external APIs) to be injectable via parameters.
> - Do not modify the test code (if you believe a test is wrong, leave it untouched and explain why).
> - Do not make out-of-scope edits (refactoring unrelated code, adding new libraries, etc.).
> - Run the tests at the end and show the exact commands executed and results.
>
> `[test file(s) whose expected results have been confirmed against requirements/spec by a human]`

#### Staged bug fix
1. **Step 1 — Fact-finding and root-cause analysis (read-only)**
   > Investigate the facts and root cause of the bug below and propose a fix approach (do not edit code yet).
   > - Bug details: `[symptoms, trigger conditions, expected behavior]`
   > - Logs/data: `[error logs and data with PII and credentials masked]`
   > - Summarize occurrence time, conditions, and impact scope from the logs/data (separate facts from hypotheses).
   > - Write a failing reproduction test based on verified facts and confirm that it fails.
   > - Provide the root cause and evidence (corresponding code and log locations).
   > - Check whether other places share the same root cause.
   > - Provide the fix approach, impact scope, and verification method (compare options if multiple exist).

2. **Step 2 — Human approval**
   *(Human reviews and approves the verified facts, reproduction test, root cause, and fix approach.)*

3. **Step 3 — Fix and verify**
   > Implement the fix strictly according to the approved approach, run all tests including the reproduction test, and confirm they all pass. If a different approach is needed, stop and report. At the end, report the root cause, changes made, commands executed, and results.

---

### 5. Quality verification phase

#### Specification conformance check *(run in a separate session from implementation)*
> Check the changes below against the specification:
> - Whether every requirement in the specification is implemented (label each item: `Implemented` / `Not implemented` / `Partial`)
> - Whether all exception cases listed in the specification have tests
> - Whether any behavior not present in the specification was added
>
> Report only issues affecting correctness; exclude formatting or personal style preferences.
> - Specification: `[paste specification and acceptance criteria]`
> - Changes: `[target PR, branch, or files]`

#### Code review request
> Review the changes below across these dimensions:
> 1. Security: input validation at boundaries, parameterized queries (no injection), authentication and least-privilege authorization, output escaping, no internal details (stack traces/SQL/paths) in error messages, no secrets or PII in code/logs, modern standard cryptography (no MD5/SHA-1, weak keys, custom crypto, or hardcoded keys), safe deserialization (no eval/dynamic code execution), and untrusted-data handling for external/AI inputs and tool outputs
> 2. Correctness: exception/error handling, boundary values, state and ordering assumptions
> 3. Missing tests: untested normal flows, validation errors, authorization failures, external dependency failures, and regressions
> 4. Performance and resource safety: bottlenecks, unbounded loops, queries, or resource consumption
> 5. Usability and accessibility: input validation, error-prevention design (fail-safe/foolproof defaults, clear actionable error messages), keyboard navigation, and screen-reader/assistive-technology support (WCAG 2.2 Level AA where web UI applies)
> 6. Licensing and copyright: copied third-party code, license compatibility, attribution requirements
>
> Classify each finding as `Critical (must fix before release)`, `Action required`, or `Minor`, cite the exact location, and exclude formatting or personal style preferences.
> - Changes: `[target PR, branch, or files]`

#### CI/CD, supply chain, and external tool (MCP) security review
> Review the CI/CD configuration, dependencies, and external tool/MCP integrations below for supply-chain and automation risks:
> - Branch protection, least-privilege CI/IAM permissions, and secret isolation on untrusted/external pull requests
> - Lockfile pinning, immutable commit-SHA pinning for third-party CI actions, SBOM/dependency vulnerability scanning (prioritizing actively exploited or externally reachable high-impact flaws)
> - External tools / MCP servers pinned to explicit versions, scoped to least privilege, isolated from production environments, and treating all external responses strictly as untrusted data rather than instructions
>
> Cite the exact file/config location for each finding and list concrete remediation steps.
> - Target configuration: `[CI workflows, lockfiles, MCP/tool config]`

#### Bug exploration *(run in a separate session from implementation)*
> Read the specification and implementation below and list input examples that cause behavior to diverge from the specification:
> - Focus on boundary values, empty inputs, duplicates, ordering, concurrency, and error handling.
> - Check for race conditions (if asynchronous) and malicious inputs.
> - For each example, cite the relevant code location and explain the difference between expected and actual behavior.
> - Avoid guessing—explicitly mark anything uncertain.
> - Specification: `[paste specification]`
> - Implementation: `[target files/directories]`

---

### 6. Staged TDD prompts

1. **Step 1 — Write tests**:
   > First write tests that satisfy the specification below. Do not implement yet.
   > Specification: `[paste specification and acceptance criteria]`
2. **Step 2 — Confirm expected results**: *(Human verifies test expectations against requirements and specification.)*
3. **Step 3 — Confirm failure**:
   > Run the tests, confirm they fail, and display the results.
4. **Step 4 — Minimal implementation**:
   > Without modifying the tests, write the minimal implementation needed to make them pass and display the execution results.
5. **Step 5 — Refactor**:
   > Clean up the code while keeping all tests passing, and display the final test results.

---

### 7. Release, operations, and maintenance phase

#### Regression (characterization) tests before legacy changes
> Before modifying the code below, create tests that record its current behavior:
> - Record current input/output pairs directly as expected results (without judging conformance to a spec).
> - Prioritize externally visible behavior (UI, APIs, file outputs).
> - Ensure regressions outside the change scope will be detected.
> - Target code: `[files/functions to modify]`

#### Release notes and ops change summary
> Based on the changes below, draft user-facing release notes and an operations-focused change summary:
> - For users: Explain changes and impact in plain, accessible language.
> - For operators: Note configuration changes, data migrations, and rollback steps.
> - Mark anything that cannot be determined from the changes as `To confirm`.
> - Changes: `[target scope, e.g., commits/PRs since last release tag]`

#### Incident log analysis and root-cause candidates
> Analyze the incident logs below and organize likely root-cause candidates:
> - Rank root-cause candidates by likelihood and cite supporting log locations.
> - List additional diagnostic steps needed to confirm the cause.
> - Propose temporary mitigations and permanent fixes.
> - Avoid guessing—explicitly mark anything unknown as `Unknown`.
> - Incident logs: `[paste logs with PII and credentials masked]`
