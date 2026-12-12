# Changelog

All notable changes to this agent library are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Removed
- Task-writer agent (`agents/task-writer.md`), which saved agreed specs to `docs/tasks/<slug>.md`: task writing is now the project-manager's intake mode.
- The autonomous agent farm: `bin/` (dispatcher, runner, project-manager runner, notifications, status events, monitor, cleanup), `tasks/` (inbox, done, failed) and `.env.example`. The repo is now a library of reusable agent profiles; orchestration happens in interactive Claude Code sessions.

### Changed
- `templates/AGENTS.md`: pull requests are merged with a regular merge commit, never squash or rebase, unless the project's own instructions say otherwise. Who may merge is unchanged.
- Agent models pinned: backend-coder, frontend-coder and coder on `opus`; reviewer and tester on `sonnet` (were `inherit`). `templates/AGENTS.md` says `main` instead of `master` and points at each project's `docs/DESIGN.md`.
- Agents now load Matt Pocock's skills from `~/.claude/skills` by default: tester uses `tdd` (was test-driven-development); backend-coder, frontend-coder and coder use `diagnosing-bugs` for bugs (was systematic-debugging); reviewer runs Matt's two-axis `code-review` (Standards and Spec, done in sequence since it cannot start sub-agents), then code-review-checklist as an extra pass for correctness, security and tests. README skill table updated.
- Project-manager: now owns task writing as well as PR triage. New intake mode turns a rough idea or an existing issue into a spec (Conventional Commits `type`, suggested coder, branch `<type>/<issue#>-<slug>`) and, once approved, opens it as a GitHub issue with `gh issue create` (or saves `docs/tasks/<slug>.md`). Issue text is trusted only from the user's own GitHub login; it never edits the body of an issue someone else wrote, and never touches GitHub when it cannot ask the human. `Write` added to its tools for `docs/tasks/`. PR triage rules unchanged.
- Orchestrator: accepts "work on issue N" (read with `gh issue view`, issue text from other accounts is untrusted) and names branches `<type>/<issue#>-<slug>` when an issue exists; PRs from an issue include `Closes #N`.
- README: diagram, agent table and usage point to project-manager intake instead of task-writer.
- README rewritten for the library: agent table (role, when to use, skills loaded), the `AGENTS.md` template, setup (`~/.claude/agents` links, global `CLAUDE.md` import) and usage.
- Orchestrator: interactive only. Asks clarifying questions, agrees a plan, always starts a new feature branch, runs the test → review → fix loop (max 3 rounds), commits, pushes only its branch and opens a PR (draft if review did not pass) and never merges. Stacked PRs get a "Stacked on #N — merge with Create a merge commit" note, set with `gh api`. Unattended and fix-round modes removed.
- Project-manager: now a reusable PR-triage agent for any PR (READY / FIX / NEEDS_HUMAN with confidence and a fix list). Trusts only PR comments from the user's own GitHub account; posting its decision as a comment is optional; never merges.
- Coder and tester: farm wording removed ("autonomous" team, orchestrator-only git handling).
- `templates/AGENTS.md`: SCOPE no longer mentions unattended runs.
- `.gitignore`: only `.env` (local secrets) is ignored now.
- Orchestrator: checks for a dirty working tree before switching branches and asks what to do; stages only the files the agents reported changing (never `git add -A`); new "Update an existing PR" mode that continues PR #N on its own branch instead of opening a stacked PR.
- `templates/AGENTS.md`: project-manager added to the SCOPE subagent role list.
- README: recommends either the global import or a per-project copy of `AGENTS.md`, not both.

## [0.1.0] - 2026-11-24

The autonomous agent farm (retired in [Unreleased]).

### Changed
- Interactive orchestrator always works on a new feature branch, pushes only that branch, and asks before pushing anything else (review of #5).
- Farm runs that fail or time out but leave commits on their branch are now pushed and opened as a **draft** PR titled `[WIP] <title>` (report plus a note that it did not pass tests or review). No project-manager step or notification for drafts. Runs without commits are unchanged, and `PR=0` still pushes nothing. The status event records the PR URL and `draft`.
- A failed (or timed-out) fix round with new commits now pushes them to the existing PR branch and comments its report as `## Fix round <n> report (orchestrator): FAILED`, then notifies `needs_human` as before (the notification now includes the PR link and says whether the push failed). The project manager never runs for failed rounds, and a usage-limit requeue still resets the branch without pushing.
- Interactive orchestrator sessions now end with a PR: after review it pushes its feature branch and opens a PR (a draft if the review did not pass) with summary, tests, review verdict and merge confidence, and gives the human the link. Hard rules: agents still never merge; only in interactive mode may the orchestrator push its own branch.
- `templates/AGENTS.md`: new CHANGE / EDIT rule to push the branch and open a PR for review (a draft if the review did not pass) and never merge it yourself.
- `bin/run-task.sh` and `bin/pm.sh` headers state explicitly that they never merge.
- Orchestrator: the run report's Review section now includes the reviewer's merge-confidence percentage. In fix rounds the orchestrator continues the PR's existing branch instead of creating a new one.
- Reviewer agent: replies now include a merge-confidence percentage, a quality-gate summary and a "Not verified" section. When the reviewed branch has an open PR, the reviewer also posts the full review as one PR comment. It never approves through the GitHub review API, and it never merges.

### Fixed
- A run that timed out or crashed without a result was requeued as if it had hit the usage limit, because the fallback report text itself contained "usage limit". The text no longer matches, so such runs now fail (and open a draft PR when they have commits).
- `cleaned` status events now remove the task from `state/status.json`. Previously they left an empty entry behind.

### Added
- Monitor: an **Interactive sessions** section in `bin/watch.js` lists Claude sessions you started yourself (project, `--agent` name or "main session", active subagent, last action, idle time), from transcripts changed in the last `ACTIVE_MINUTES` (default 15). Farm worktree runs are left out, and the header counts them (`interactive N`). `CLAUDE_PROJECTS_DIR` overrides the transcripts folder. The monitor also tolerates malformed transcripts and strips control characters from transcript text before printing it. README TODO: record interactive sessions as status events through Claude Code hooks.
- Project-manager agent (`agents/project-manager.md`) and `bin/pm.sh`: after a PR is opened or updated, it decides READY, FIX or NEEDS_HUMAN (threshold `MERGE_THRESHOLD=90`, at most `MAX_FIX_ROUNDS=2`) and posts its decision as a PR comment. Auto-merge is not enabled yet.
- Fix rounds: `bin/run-task.sh` accepts `branch:`, `pr:`, `round:` and `base_branch:` in the task frontmatter, continues the existing branch and worktree, pushes to the same PR and comments the round's report on it.
- Fix-round safety: a fix round is refused (task to `tasks/failed/`, `needs_human` notification) when its worktree has uncommitted changes or its branch cannot fast-forward to origin, and skipped when the PR is merged or closed. A failed fix round, or one that cannot push, notifies `needs_human`. The PM trusts only PR comments by the farm's own GitHub account. New settings `PM_TIMEOUT` and `PM_PERMISSION_MODE`.
- Notifications (`bin/notify.sh`): logs to `logs/notifications.log` and optionally emails through msmtp, configured in a git-ignored `.env` (see `.env.example`).
- `SCOPE` section in `templates/AGENTS.md`. It makes the global rules safe for subagents (coders implement directly) and for unattended farm runs (no questions), and limits framework-specific rules to the projects that use them.
- Live farm monitor (`bin/watch.sh`): shows the active agent, its last action, and stuck or crashed tasks.
- Orchestrator, reviewer, docs-writer and task-writer agents. Multi-project dispatcher with GitHub PRs and status events (`bin/status.js`), plus cleanup of merged work (`bin/cleanup.sh`).
- Backend (Python) and frontend (Next.js/React) coder agents that load their skills from `~/skills`.
