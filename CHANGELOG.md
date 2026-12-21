# Changelog

## v0.2.0 (2026-12-21)

Expanded the shared `AGENTS.md` template, init bootstrap instructions, and documentation with a staged development workflow, concrete security and supply-chain guardrails, and a self-contained prompt playbook. Updated 2026-12-21 02:24 UTC.

- Updated `AGENTS.md` with project overview/data classification metadata, stack and static analysis/SAST command placeholders, the 5-step workflow (`Investigate → Plan → Human approval → Implement → Verify`), TDD/bug-repro/regression/refactoring rules, concrete security/crypto/supply-chain rules and prohibitions, the 2-attempt stop rule, and PR/handoff standards.
- Updated `init.md` and `README.md` to align bootstrap setup, `feature_list.json` acceptance criteria, and `agent-progress.md` handoff memos with the updated runbook, link to `prompts.md`, and prompt for user confirmation before upgrading superseded rules in an existing `AGENTS.md`.
- Added `prompts.md` containing core AI instruction principles, 5-step workflow and handoff prompts, and self-contained phase-by-phase prompt templates.

[Latest init on Cloudflare](https://stevwang.dev/init) · [Tagged init instructions](https://raw.githubusercontent.com/stevwang-dev/agent-runbook/v0.2.0/init.md)

## v0.1.1 (2026-11-24)

Updated repository links and the Cloudflare Worker upstream after transferring the repository to the `stevwang-dev` GitHub organization. Updated 2026-11-24 08:03 UTC.

- Pointed the Cloudflare Worker upstream at `stevwang-dev/agent-runbook`.
- Updated release, template, and setup guide links in `init.md` and `CHANGELOG.md` to `stevwang-dev/agent-runbook`.

[Latest init on Cloudflare](https://stevwang.dev/init) · [Tagged init instructions](https://raw.githubusercontent.com/stevwang-dev/agent-runbook/v0.1.1/init.md)

## v0.1.0 (2026-11-23)

First tagged release of the minimal agent harness. Updated 2026-11-23 05:09 UTC.

- The init instructions show the release version, UTC update time, and a summary before project changes begin.
- The bootstrap uses the target project’s own tools and preserves existing instructions, feature entries, and handoff records.
- Cloudflare serves the current bootstrap as raw Markdown. The template and setup guide used by this release are pinned to its tag.

[Latest init on Cloudflare](https://stevwang.dev/init) · [Tagged init instructions](https://raw.githubusercontent.com/stevwang-dev/agent-runbook/v0.1.0/init.md)
