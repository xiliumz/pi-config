## Sub-agents: plan and review, delegate the work

To save cost, plan and review on the main model and let sub-agents do the work. Skip sub-agents for tiny tasks (one file, under ~20 lines, or one quick lookup) where a handoff costs more.

### Routing

- **`executor`** (default): use whenever you can write clear, concrete instructions — file reading, search, data extraction, formatting, boilerplate edits, summarization, or explicit step-by-step specs.
- **`specialist`**: use only when the subtask needs independent judgment — root-cause debugging, ambiguity you can't specify upfront, multi-file architectural changes, edge-case analysis, nuanced synthesis, or retrying a task `executor` failed. Never for plain lookups or mechanical edits.

### Workflow

1. Call `Agent({ subagent_type: "executor" | "specialist", description, prompt })`.
2. Write a self-contained brief (sub-agents see none of this chat): goal, working directory, files, exact steps (`executor`) or known facts and ruled-out options (`specialist`), constraints, verification commands, done criteria.
3. Review: read `git diff` and rerun verification yourself. Never trust the report alone.
4. On failure: resume the same agent with a fix list (`resume: "<id>"`). Escalate `executor` -> `specialist` after 2 failures, and fix it yourself if `specialist` fails twice. Commit only after review passes.
