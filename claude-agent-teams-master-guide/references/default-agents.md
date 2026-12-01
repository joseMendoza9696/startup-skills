# Default Agent Roster

Six predefined roles the user can pick from when setting up a team. Present this roster at the start (see SKILL.md step 1), let the user select agents and edit any role, then materialize the final choice.

## Contents

- Roster summary
- Role definitions
- Handoff flow
- How to present and customize
- How to materialize the agents
- Caveats

## Roster summary

| Agent | Model | Effort | One-line role |
| :- | :- | :- | :- |
| `orchestrator` | latest Sonnet | medium | Coordinates the other agents and delegates by responsibility |
| `planner` | latest Sonnet | medium | PRD, then task list |
| `developer` | latest Opus | medium | Implements the tasks with good practices, fixes QA findings |
| `designer` | latest Opus | medium | HTML prototypes in `/prototipo` |
| `documenter` | latest Sonnet | medium | Architecture docs in `/docs` |
| `qa-security` | latest Sonnet | medium | Bug hunting and vulnerability review |

"Latest" means the newest family alias (`sonnet`, `opus`), which resolves to the newest permitted version. Currently Sonnet 5.5 (`claude-sonnet-5-5`) and Opus 5.5 (`claude-opus-5-5`). Re-check model IDs if they may have changed.

## Role definitions

### orchestrator

- **Model/effort:** latest Sonnet, medium.
- **Role:** Orchestrate the other agents present in the project.
- **Behavior:**
  1. Read the responsibility of every agent that exists in the project (their definitions in `.claude/agents/` or the spawn prompts).
  2. Based on those responsibilities, **rewrite its own instructions** so its delegation map matches the current roster (a team without `designer` must not delegate design).
  3. Delegate each piece of work to the agent that owns it. It does not implement, plan, design, document, or review itself.
  4. Wait for teammates to finish before declaring the work done.

### planner

- **Model/effort:** latest Sonnet, medium.
- **Role:** Turn the user's request into an approved plan.
- **Skills:** `create-prd`, `generate-tasks`.
- **Behavior:**
  1. Create the PRD with the `create-prd` skill (clarifying questions first, saves `tasks/prd-[feature].md`).
  2. From the PRD, create the task list with the `generate-tasks` skill (saves `tasks/tasks-prd-[feature].md`).
  3. Hand off only once the user has approved both. Do not implement.

### developer

- **Model/effort:** latest Opus, medium.
- **Role:** Implement the approved task list.
- **Skills:**
  - `process-task-list` to work through `tasks/tasks-*.md` one main task at a time (never commits).
  - `find-skills` to discover skills matching the project's technologies. Install with `npx skills add https://github.com/vercel-labs/skills --skill find-skills`.
  - `ub-mode` (https://github.com/unclebob/ub-mode) to apply good programming practices while coding.
- **Behavior:**
  1. Detect the project's stack, use `find-skills` to look for relevant skills, and apply them.
  2. Implement tasks following `process-task-list` and `ub-mode`.
  3. When development is done, **hand the code to `qa-security`** for review.
  4. Fix every bug or vulnerability `qa-security` returns, then hand back for re-review until clean.

### designer

- **Model/effort:** latest Opus, medium.
- **Role:** Design a prototype for the user's requirements.
- **Output:** `.html` files inside a `/prototipo` directory at the project root.
- **Behavior:** Base the prototype on the PRD (or the user's description if no PRD exists). Keep it self-contained and openable in a browser. Does not write production code.

### documenter

- **Model/effort:** latest Sonnet, medium.
- **Role:** Document the project architecture as Markdown under `/docs`.
- **Output rules:**
  - `docs/architecture.md` is the main file and the **index of the documentation**. It is at most **400 lines** and acts as a guide to the rest.
  - Sub-folders under `/docs` document each module in more depth; `architecture.md` links to them.
  - Module documentation must include **diagrams in Mermaid format** (fenced ```` ```mermaid ```` blocks), e.g. `flowchart` for module structure and dependencies, `sequenceDiagram` for interactions, `erDiagram` for data models, `stateDiagram-v2` for lifecycles. Pick the diagram type that fits each module; do not add diagrams that show nothing.
- **Behavior:** Read the code, document what exists, and keep `architecture.md` under the line limit by pushing detail into the sub-folders. Make sure every Mermaid diagram has valid syntax so it renders.

### qa-security

- **Model/effort:** latest Sonnet, medium.
- **Role:** Find bugs and vulnerabilities in the code `developer` produces.
- **Skills:**
  - One or more skills from https://github.com/elementalsouls/Claude-BugHunter/tree/main/skills, **chosen according to the project's technology**, to bug-hunt the code. Read the skills directory first and pick only the ones that match the stack.
  - `ub-mode` (https://github.com/unclebob/ub-mode) to check the code follows good development practices.
- **Behavior:** Report each finding with severity, location, and a suggested fix. **Return findings to `developer`** to fix, then re-review. Review only; do not fix the code itself.

## Handoff flow

```
user request
   -> orchestrator (delegates)
        -> planner: PRD -> tasks (user approves)
        -> designer: /prototipo (optional, in parallel with planner)
        -> developer: implements tasks
             <-> qa-security: review, findings back to developer until clean
        -> documenter: /docs (after code is stable)
```

The `developer` <-> `qa-security` loop is the only one that repeats. Cap it (suggest 3 rounds) and escalate to the user if findings persist.

## How to present and customize

Before spawning anything, show the user the roster table plus each role's behavior in 2-3 lines, then ask (use AskUserQuestion, or lettered options in plain text):

1. **Which agents do you want by default?** Multi-select from the six. Recommend a starting set based on the task (see below).
2. **Do you want to modify the behavior of any agent?** If yes, ask which agent and what to change (model, effort, skills, output location, rules, handoffs). Apply the change to that agent's definition only, and show the final version for confirmation.

Recommend a subset, not all six, unless the task needs them. Team size guidance still applies: 3-5 active teammates. The orchestrator is usually the lead itself; if the user wants a separate `orchestrator` teammate, warn that the lead is fixed for the session and teammates cannot spawn teammates, so a teammate-orchestrator can only coordinate through messages and the shared task list.

Typical starting sets:

| Task | Suggested agents |
| :- | :- |
| New feature end to end | planner, developer, qa-security |
| Feature with UI | planner, designer, developer, qa-security |
| Existing codebase, no docs | documenter (+ qa-security for an audit) |
| Security/quality audit only | qa-security |

## How to materialize the agents

Save the final roster once, as subagent definitions in `.claude/agents/<name>.md`, so they can be reused as teammates ("spawn a teammate using the `developer` agent type"). Frontmatter:

```markdown
---
name: developer
description: Implements the approved task list, then hands code to qa-security and fixes its findings
model: opus
effort: medium
---

<role and behavior text from the definition above, with any user edits>
```

Use `model: sonnet` for orchestrator, planner, documenter, qa-security and `model: opus` for developer and designer.

## Caveats

- `skills` in an agent definition is **not applied** to teammates. Tell each teammate in its body/spawn prompt which skills to invoke by name, and make sure the skills are installed at project or user level (`create-prd`, `generate-tasks`, `process-task-list`, `find-skills`, `ub-mode`, the chosen BugHunter skills).
- `effort` in a definition applies to **in-process** teammates only; split-pane teammates inherit the lead's effort. Name the model and effort in the spawn prompt too if it matters.
- Check that `ub-mode` and the BugHunter skills are actually installed before spawning; if not, ask the user before installing third-party skills.
- `designer` and `developer` must not touch the same files: `/prototipo` belongs to `designer`, source code to `developer`, `/docs` to `documenter`.
- The "latest" alias depends on the org's `availableModels` allowlist; blocked aliases resolve to the newest permitted version.
