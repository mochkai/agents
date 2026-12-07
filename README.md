# Agents

A library of reusable Claude Code agent profiles and a shared rules template. There is no runner here: you drive the agents yourself from interactive Claude Code sessions (CLI, VS Code or the desktop app), and they work in any project.

```
claude --agent project-manager ──► intake: agreed spec as a GitHub issue (or docs/tasks/<slug>.md)
claude --agent orchestrator    ──► backend-coder / frontend-coder / coder ──► tester ──► reviewer ──► docs-writer ──► commit ──► PR
                                   (fails or changes requested → back to the owning coder, max 3 rounds)
project-manager                ──► PR triage: READY / FIX / NEEDS_HUMAN
```

## What's here
### Agent profiles (`agents/*.md`)
| Agent | Role | When to use | Skills it loads (Matt Pocock's in `~/.claude/skills`, others in `~/skills`) |
|---|---|---|---|
| `orchestrator` | plans with you, delegates, runs the test → review → fix loop, commits on a new branch, opens a PR | start a session with `claude --agent orchestrator` in a project (main session only) | none (each specialist loads its own) |
| `project-manager` | intake: turns a rough idea or an issue into a precise spec, published as a GitHub issue (or `docs/tasks/<slug>.md`); PR triage: reads a PR, its reviews and CI, and decides READY, FIX or NEEDS_HUMAN with a confidence and fix list; never changes code or merges | intake: start a session with `claude --agent project-manager` before handing work to the orchestrator (main session, since it asks questions); triage: on any PR, as a subagent or a session | none |
| `backend-coder` | Python: ruff, mypy or pyright, pytest, docstrings | subagent for `.py` / backend work | always: verification-before-completion; when fixing bugs: diagnosing-bugs (Matt Pocock) |
| `frontend-coder` | Next.js, React, TypeScript, accessibility | subagent for UI work | always: frontend-design, verification-before-completion; when fixing bugs: diagnosing-bugs (Matt Pocock) |
| `coder` | everything else (other languages, config, infra) | subagent | always: verification-before-completion; when fixing bugs: diagnosing-bugs (Matt Pocock) |
| `tester` | writes and runs tests, then reports PASS or FAIL | subagent after every coder round | always: tdd (Matt Pocock), verification-before-completion; for web UI: webapp-testing |
| `reviewer` | read-only review: APPROVE or CHANGES REQUESTED, merge confidence, findings; comments on the PR if one exists | subagent after the tests pass | always: code-review (Matt Pocock), then code-review-checklist |
| `docs-writer` | changelog.md and README (on Haiku) | subagent after the change is approved | none |

Nothing ever merges: the agents push at most their own feature branch and open a PR, and you merge.

### Rules template (`templates/AGENTS.md`)
Your global working rules (planning, branching, changelog, testing, UI design). Its SCOPE section makes them safe for subagents, which follow their role instructions where they conflict.

## Setup
Link the profiles into `~/.claude/agents/` so every Claude Code session (CLI, VS Code, desktop app) can use them:
```bash
mkdir -p ~/.claude/agents && ln -sfn ~/agents/agents/*.md ~/.claude/agents/
```
Load the rules globally by adding this line to `~/.claude/CLAUDE.md`:
```
@~/agents/templates/AGENTS.md
```

## Usage
- **Per project (optional):** copy `templates/AGENTS.md` into the project root and add a `CLAUDE.md` containing `@AGENTS.md`, so the rules travel with the repo and can be tuned for it. Use one or the other: if you also import it globally, it loads twice. Prefer the global import on your own machine, and a per-project copy for repos other people use.
- **Spec a task:** `claude --agent project-manager` (intake mode), then agree the spec; it opens a GitHub issue (or saves `docs/tasks/<slug>.md` if you prefer).
- **Build it:** in the project, `claude --agent orchestrator` and ask it to work on issue #N or implement the spec (or describe the task directly). It asks questions, plans, delegates, and ends with a PR link.
- **Fix an existing PR:** run `project-manager` on the PR, then in `claude --agent orchestrator` ask it to fix PR #N with the fix list. It checks out the PR branch, commits and pushes there (never force-pushes), comments a summary on the PR, and does not open a new PR.
- **Delegate directly:** from any session, ask for a specific agent (for example "use the reviewer on this diff", or "run project-manager on PR 12").

## Skills
The agents read their skills from `~/skills` (the [skills repo](https://github.com/mochkai/skills)) when they start. A project skill with the same name in `.claude/skills/` wins.

code-factory (a separate repo, in progress) will reuse these profiles.
