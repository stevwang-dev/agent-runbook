# Minimal agent harness

Give coding agents a shared way to check the project, complete one feature, and leave a handoff that another agent can resume. The workflow and feature list format stay the same across projects. Each project supplies its own commands, architecture rules, acceptance criteria, and initial feature data. [Learn Harness Engineering templates](https://walkinglabs.github.io/learn-harness-engineering/en/resources/templates/), [Anthropic's research on long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents).

To have an agent set up the harness in an existing project, open that project and use this prompt.

> Init project use instructions: https://stevwang.dev/init

The init instructions ask the agent to show the release version, UTC update time, and what changed before setup. [Release history](CHANGELOG.md).

## Set up a project

Set up these four parts in the project root. The startup entry point can be a file or an existing project command.

| Part | What to configure |
| --- | --- |
| `AGENTS.md` | The shared instructions covering project overview and data classification, stack and static analysis/SAST commands, 5-step workflow (`Investigate → Plan → Human approval → Implement → Verify`), TDD/regression/bug-repro rules, security and supply-chain guardrails, prohibitions, 2-attempt stop rule, and PR/handoff standards. Merge into existing instructions and retain project rules such as module boundaries and quality thresholds. [Runbook template](AGENTS.md), [AGENTS.md format](https://agents.md/). |
| Startup entry point | A documented command that checks for required tools, runs the project's baseline checks, and reports version control status if available. If implemented as a script, resolve project paths relative to the script so it also works when called from a subdirectory. Make it executable where the project expects direct execution. Return a nonzero exit status for missing tools or failed checks and preserve existing workspace changes. |
| `feature_list.json` | A JSON array of features. Each feature has a unique `id`, a `name`, a `description`, an `acceptance_criteria` array of testable statements (covering normal and exception cases), and a `status` of `todo` or `done`. Seed `done` entries only when existing verification supports them. |
| `agent-progress.md` | A handoff log with newest entries first. Record the date, feature ID or task, purpose and completion criteria, completed work with verification commands and results, remaining work and next step, design decisions (with rationale) and unresolved items, related files/branch/PR, and blockers (with no confidential information or secrets). Record the harness setup and its actual verification results in the first entry. |

Document the full verification command or sequence (tests, lint/static analysis, and SAST) alongside the startup command. Include any extra checks required by the affected environment. A project can use its existing task runner or a script suited to its environment, such as `init.sh` in a project that uses Bash.

For reusable, self-contained prompt templates across planning, requirements, design, implementation, quality verification, staged TDD, and release/operations, see the [phase-by-phase prompt playbook](prompts.md).

A new `feature_list.json` can start with one item.

```json
[
  {
    "id": "FEAT-001",
    "name": "Export filtered results",
    "description": "Let users download the results matching the current filter as CSV.",
    "acceptance_criteria": [
      "When rows match the current filter, the CSV contains a header and only those matching rows.",
      "When no rows match the current filter, the CSV contains only the header."
    ],
    "status": "todo"
  }
]
```

## Start an agent session

Open the project in your coding agent. If the tool does not load the root `AGENTS.md` automatically, ask it to read the file before starting. You can also attach the file or paste it into the session. If your agent supports user-wide instructions, you can put the instruction to read the project's `AGENTS.md` there. Tools that use a different instruction file may also support importing the shared runbook. [Claude Code loading and imports](https://code.claude.com/docs/en/memory#agentsmd).

To assign a specific feature, use a prompt like this.

> Read the root `AGENTS.md` and follow it. Complete FEAT-001.

To continue a handoff, use this prompt.

> Read the root `AGENTS.md` and follow it. Resume the unfinished feature named in the latest handoff. If no feature is named, pick one `todo` from `feature_list.json`.

The agent runs the baseline checks before editing, follows the 5-step workflow (`Investigate → Plan → Human approval → Implement → Verify`) on one feature, stops and confirms with a human if the same fix fails twice or requirements are ambiguous, and records the verification results in the handoff. A failed, interrupted, or unavailable required check keeps the feature at `todo`. In a version-controlled project, the agent commits the verified changes locally unless asked to leave them uncommitted.

## Verify the setup

1. Check the startup command's syntax where applicable. Invoke it from the project root and from a subdirectory. Simulate a failed check and confirm the command returns nonzero. Confirm that it reports existing workspace changes without modifying them.
2. Parse `feature_list.json` and check required fields, unique IDs, and valid statuses. For each seeded `done` entry, confirm which existing test or other check verifies its acceptance criteria.
3. Run the project's full verification (tests, static analysis, and SAST where available) and write the results in the first progress entry. Rehearse a handoff with an unfinished item and confirm the next session can identify it. Confirm a failed or interrupted required check leaves that item at `todo`.
4. If the project uses version control, commit the verified harness setup together in one local commit.

## Upgrade from an earlier version

To upgrade a project initialized with an earlier `agent-runbook` version (such as `v0.1.x` to `v0.2.0`), run the init instructions against the project:

> Upgrade project harness using instructions: https://stevwang.dev/init

- **Rule-upgrade approval**: Before editing an existing `AGENTS.md`, the agent compares it with the new template, summarizes proposed rule upgrades (adding `Overview` and `Stack and commands`, replacing superseded `v0.1.x` workflow/3-retry sections with the 5-step workflow and 2-attempt stop rule, and flagging `TBD` metadata), and asks for your confirmation.
- **Preserved project rules and data**: Project-specific architecture, quality, and domain rules in `AGENTS.md` stay intact. `feature_list.json` is backward-compatible (existing entries remain untouched), and historical `agent-progress.md` entries stay as-is while new entries use the expanded handoff memo fields.

## Maintain the public endpoint

The Cloudflare Worker serves `main/init.md` as raw Markdown at `https://stevwang.dev/init`. To publish a new harness release:

1. Update the version, UTC timestamp, change summary, and tag-pinned links in [init.md](init.md). Add the release entry to [CHANGELOG.md](CHANGELOG.md).
2. Commit the release and push `main` and the matching version tag together. Publish a GitHub release using the changelog entry and include links to the live Cloudflare endpoint and the tagged instructions.
3. Verify that the live endpoint returns the new release header and that the tagged template links resolve. Cloudflare picks up Markdown changes from `main`.

For a Worker change, run `node --test cloudflare/worker.test.mjs` and deploy with `wrangler deploy --config cloudflare/wrangler.jsonc` from the repository root. [Cloudflare Worker routes](https://developers.cloudflare.com/workers/configuration/routing/routes/).
