# orca-token-saver

An agent skill for spending fewer tokens when running models and agents in
Orca (Claude, Codex, Antigravity, Copilot, OpenCode).

在 Orca 中调用模型时节省 token 的 Agent Skill。由 Claude（Antigravity）与 Codex 联合编写。

## Contents

- `SKILL.md` — core guidance: model/effort routing, fixed-overhead trimming,
  output capping, worker delegation, long-session handling, checklist.
- `references/codex.md` — Codex-specific settings (config.toml, profiles,
  AGENTS.md size, tool output limits, compaction). Loaded only when needed.

## Install

```bash
git clone https://github.com/jiangduojiangduo-cloud/orca-token-saver ~/.agents/skills/orca-token-saver
```

Triggers on phrases like "save tokens", "省token", "节省token", "上下文太长",
or before starting Orca workers.
