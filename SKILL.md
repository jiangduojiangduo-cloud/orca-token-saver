---
name: orca-token-saver
description: >-
  Use when saving tokens, reducing model cost, managing context or quota, or
  planning expensive reads or worker runs in Orca (Codex, Claude, Antigravity,
  Copilot, OpenCode). Triggers include 省token, 节省token, 降低消耗, 上下文太长,
  and long sessions or repeated rate-limit issues. Also apply it proactively
  before starting Orca workers, reading large files, or running noisy commands.
---

# Orca Token Saver

## Match the model and effort to the work

- Use the lightest model that can finish the task reliably. Start with low
  reasoning effort where supported for mechanical work. Raise it for tasks
  that need deeper reasoning or when a cheaper pass would cause rework.
- Find the target's IDs with `orca agent installed` and
  `orca agent models --agent <id> [--worktree <selector>]`. For a new launch,
  `orca agent launch` and `orca orchestration worker-start` accept
  `--model <id> --effort <level>` where supported. Effort requires a model.
  Use a level supported by that agent and model.
- Read [Codex settings](references/codex.md) for Codex defaults, profiles,
  AGENTS.md, compaction, and tool output limits.

## Control what enters context

- Search for the symbol or failure before reading. Use a bounded match
  or line range. Never read lockfiles, generated files, or whole large files.
- Cap noisy output at the source: PowerShell `| Select-Object -First 40`
  (or `-Last 40`), POSIX `| head -n 40`; quiet flags such as `git status -s`,
  `git log --oneline -n 10`, `--reporter=dot`. Request concise test reports with enough surrounding
  output to diagnose a failure and preserve the original exit code.
- Keep always-loaded project instructions short. Move task-specific
  procedures into linked files and load them when needed.
- Use `orca skills installed` and `orca mcp list` to inventory skills and
  Orca-managed servers. Confirm what the target session actually exposes
  before proposing configuration changes. Use `orca skills get <topic>`
  for the version-matched guide and load named references as needed.
- Look up prior decisions with `orca search "<terms>" --limit 5`.
  It searches conversation turns. Add `--agent` or `--path` to narrow it.
  Use concise output by default and JSON when you need to extract fields.

## Keep worker traffic small

- Push bulky exploration (many files, logs, web) to a subagent or worker on a
  lighter model and ask for a short summary; its scratch work never enters
  your context.
- Delegate a bounded task with a short brief and a compact deliverable.
  Include the goal, relevant paths, constraints, and how to verify the result.
  Use `--spec-file <path>` for an existing multiline brief. The worker still
  receives the brief as input.
- Ask for the outcome, evidence, and blockers with file and line pointers.
  Share a file path when both agents can access it. Prefer one owner per
  question and reuse verified results.
- For supervised work, follow Orca's wake-on-mail flow; never poll, since
  every poll is a paid turn. If you need to
  inspect output, use `orca orchestration worker-read --dispatch <id> --limit 10`.
  For mailbox recovery, use `orca orchestration inbox --run <id> --limit 10`.
  Use `--full` when the preview omits needed detail.

## Keep long sessions focused

- Use compaction when the current task still needs its history. Start a
  fresh chat for a distinct task and carry forward a short handoff with
  decisions, files, verification, and the next step.
- Keep updates and final replies proportional to the decision or result.
  Point to the evidence and include the checks and limitations that matter.
- Edit with targeted replacements, not full-file rewrites. Fetch each
  `orca skills get` guide once per session.

## Checklist before an expensive step

1. Would a lighter model or lower effort do?
2. Can I search instead of read, or cap this output?
3. Should a worker absorb this and return a summary?
4. Am I repeating something already in context?
