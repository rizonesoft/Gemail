# GEMINI.md

Follow [AGENTS.md](./AGENTS.md). This file holds only what is specific to Google Antigravity (`agy`).

- Antigravity skills live natively in `.agents/skills/<name>/` (and `.agents/rules/` holds always-on rules).
- Rules live in `.agents/rules/`.
- Subagents and orchestration: Antigravity uses native `Orchestrator (Carbon)` (`gemini-pro-orchestrator`, which manages effort internally and rejects `--effort`), planning automatically on Carbon (`<plan_execute_protocol>`), handing execution to Hydrogen via `exit_plan_mode`, and delegating to built-in subagents (`self`, `research`, `image-generator`) via `invoke_subagent` without custom `.agents/agents/` wrappers.
- On any section that touches a user interface file, read `.agents/rules/design-contract.md` (or `.claude/rules/design-contract.md`, else `AGENTS.md`) for the design contract, token source, static lint and rendered check.
