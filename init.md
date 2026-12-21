# Initialize the project’s agent harness

**Release** [v0.2.0](https://github.com/stevwang-dev/agent-runbook/releases/tag/v0.2.0) · **Updated** 2026-12-21 02:24 UTC

**What changed** Expanded the shared AGENTS.md template and init workflow with project metadata, a 5-step development flow, TDD/security/supply-chain/SAST guardrails, stop conditions, PR/handoff standards, and a self-contained phase-by-phase prompt playbook.

Before making changes, tell the user the release version, UTC update time, and what changed using the values above.

Work in the project the user wants to initialize. If its root already has an `AGENTS.md`, read it and follow the local project rules. Keep existing files and workspace changes intact. While inspecting or setting up the project, do not read or commit `.env` or credential files, and do not connect to production environments or use production data. Never guess missing facts—record unknowns as `TBD` or open questions and confirm with the user.

1. Fetch the [shared AGENTS.md template](https://raw.githubusercontent.com/stevwang-dev/agent-runbook/v0.2.0/AGENTS.md) using your HTTP fetch tool. If you have `curl`, this command prints the template for review.

   ```sh
   curl --fail --silent --show-error https://raw.githubusercontent.com/stevwang-dev/agent-runbook/v0.2.0/AGENTS.md
   ```

2. Investigate the target project (read-only): read its README, manifests, lockfiles, task definitions, design docs/ADRs, and CI configuration where available (without reading `.env` or credential files). Identify its language/runtime, dependency installation, startup/baseline checks, test commands, static analysis and SAST tools, and related documentation. Run the existing startup procedure, or run the documented setup and baseline checks in order. Record failures and pause feature work if a required check fails. For a new project without an existing toolchain, use the stack the user specified and record any checks that are still unavailable.
3. Create `AGENTS.md` at the project root from the template, or upgrade an existing `AGENTS.md`:
   - If `AGENTS.md` already exists, compare it against the template, summarize the proposed rule upgrades (new `Overview` and `Stack and commands` sections, superseded earlier-version runbook sections such as replacing the old 3-retry rule with the 5-step workflow and 2-attempt stop rule, and any `TBD` items), and ask the user to confirm the rule upgrade before editing `AGENTS.md`.
   - Once approved, merge cleanly by replacing superseded earlier-version runbook sections (avoiding duplicate or conflicting rules) while retaining all project-specific architecture, quality, and domain rules.
   - Populate the `Overview` (project name, purpose, data classification, related documents) and `Stack and commands` (language/runtime, dependency install, startup command, tests, static analysis and SAST) fields from verified project sources; mark undocumented items (such as data classification or SAST commands) as `TBD` to confirm with the user rather than guessing. Document the startup and verification commands in the project’s README or instructions, and reuse an existing startup command or add one in the project’s toolchain if it needs a single entry point.
4. Keep existing feature entries. If there is no `feature_list.json`, create it as a JSON array. Use `[]` when there are no known features to seed. Each feature has a unique `id`, a `name`, a `description`, an `acceptance_criteria` array of testable statements (such as `"When ..., then ..."` covering both normal and exception cases), and a `status` of `todo` or `done`. Seed `done` only where existing checks verify the acceptance criteria.
5. Run the project’s full applicable verification (including tests, static analysis, and SAST where available). Check the documented startup entry point and parse `feature_list.json`. Add an entry at the top of `agent-progress.md` or the project’s existing handoff log containing the date, task/purpose and completion criteria, completed work with exact verification commands and results, remaining work and next step, design decisions (with rationale) and unresolved items, related files/branch/PR, and blockers—with no confidential information or secrets. A tracked item stays `todo` until all required checks pass.
6. Review the diff, confirm no secrets or unrelated changes were introduced, and report what you verified along with any `TBD` items needing human confirmation. For a version-controlled project, apply the project’s commit rules and keep the harness changes together.

See the [harness setup guide](https://raw.githubusercontent.com/stevwang-dev/agent-runbook/v0.2.0/README.md) for the feature list example and handoff checks, and the [phase-by-phase prompt playbook](https://raw.githubusercontent.com/stevwang-dev/agent-runbook/v0.2.0/prompts.md) for reusable workflow, design, and review prompts.
