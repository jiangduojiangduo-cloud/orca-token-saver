# Codex in Orca

## Model and reasoning effort

- For one launch in Orca, select the model and effort in the UI or pass
  explicit launch flags. Discover IDs with `orca agent models --agent codex`.
  Confirm the effective selection in the target surface. Orca may supply
  its own launch values.
- For persistent Codex CLI defaults, place `model` and
  `model_reasoning_effort` at the top level of `~/.codex/config.toml`
  (or `$CODEX_HOME/config.toml` if set). Example for a host that lists this
  model:

  ```toml
  model = "gpt-6.2-sol"
  model_reasoning_effort = "low"
  ```

- For one CLI session, use
  `codex -m gpt-6.2-sol -c model_reasoning_effort=low`. In the Codex
  terminal UI, `/model` changes the current selection and `/status`
  shows session usage.
- For repeatable CLI settings, Codex 0.174.0 accepts `codex --profile routine`
  to layer `$CODEX_HOME/routine.config.toml` onto user config. Put the example
  keys above at the top of that file. Check `codex --help` on older builds,
  which may use a different profile format. A CLI profile flag applies
  when you invoke Codex directly. Orca launch model and effort are separate
  controls.

## Instructions and tool output

- Codex discovers global instructions and project instructions along the
  path to the starting directory. Keep those files concise. Put narrow
  procedures near the work or in references loaded when relevant.
  `project_doc_max_bytes` caps combined project guidance (32 KiB by default).
  Treat the cap as a guardrail. Shorten the guidance itself to avoid
  losing rules at the end of the source.
- `tool_output_token_limit` sets a per-result budget for tool output stored
  in history. Prefer targeted output at the source so the failure and
  surrounding lines survive. A lower limit can remove relevant evidence.
  `codex exec --output-last-message <file>` saves the final reply for a
  caller that only needs that reply. This is a presentation option.
- For a targeted setup investigation on Codex 0.174.0, the CLI provides
  `codex debug prompt-input`. Filter the JSON locally to the item or size
  you need before returning any output to the model. The full dump may
  contain private instructions.

## Compaction

- Use `/compact` in the Codex terminal UI when a long, active task should
  continue in the same thread. A fresh thread is usually simpler when
  changing tasks.
- `model_auto_compact_token_limit` sets the threshold for auto-compaction.
  Leave it at the model default unless repeated runs show a reason to tune
  it. A low value can cause repeated summarization and loss of detail.
  Preserve critical decisions and verification evidence before compacting.

Sources: [Codex configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference),
[AGENTS.md discovery](https://learn.chatgpt.com/docs/agent-configuration/agents-md),
[Codex CLI commands](https://learn.chatgpt.com/docs/developer-commands?surface=cli).
