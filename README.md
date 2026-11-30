# agent-selfcheck-basic

[中文说明](README.zh-CN.md)

A read-only self-check of an AI agent's configuration, designed for **small local models**. The script inspects instruction files, memory notes, skills, scheduled tasks, and settings for the agents installed on the local machine (Claude Code, Codex, Gemini CLI, Cursor, OpenCode, Windsurf, DeepSeek Harness, and the shared `~/.agents` folder) and produces a report. It modifies nothing.

This is the basic edition of [agent-selfcheck](https://github.com/40n14/agent-selfcheck). Both editions use the same script; they differ only in their instruction files. The basic edition keeps instructions short (about 3 KB instead of 11 KB) so that models with small context windows can follow them, and it limits its scope to tasks a small model can perform reliably.

| | basic | full |
|---|---|---|
| Script's own checks: broken paths, index gaps, duplicates, oversized files, leftovers | yes | yes |
| Model judges old dated lines (one word each) | yes | yes |
| Model reads whole files and compares them | no | yes |
| Fixes prepared on copies for a person to review | no | yes |

## Script-driven mode

Start a model behind an OpenAI-compatible API on the local machine, then run:

```
python scripts/selfcheck.py run --api http://127.0.0.1:5001/v1 --model "<model name>" --lang en
```

On Windows use `py` instead of `python`. The script scans the local agent configuration, sends each old dated line to the model as a one-word question, and writes `report.md`. The model sees nothing beyond those individual lines.

The skill was calibrated with DeepSeek flash 1017. Smaller models may judge less reliably; adding `--probe` runs a practice round of 20 sample lines (approximately 10 to 20 minutes on a small model) to verify accuracy before proceeding. The probe is optional and off by default; its result is stored under the `--model` name and reused for 90 days. Without it, the model's answers are used without prior verification, and the report notes this.

Common addresses:

| Server | Address |
|---|---|
| KoboldCpp | `http://127.0.0.1:5001/v1` |
| llama.cpp server | `http://127.0.0.1:8080/v1` |
| Ollama | `http://127.0.0.1:11434/v1` |
| LM Studio | `http://127.0.0.1:1234/v1` |

- The address must point to the local machine, as lines from agent notes are sent to it. To use a remote host, add `--allow-remote`.
- If the server requires an API key, store it in an environment variable and pass the variable's *name*: `--api-key-env MY_KEY_VAR`.
- Models that reason before answering require additional output space. The default allowance is 3000 tokens per answer, raised automatically when a reply is truncated. On a laptop GPU (RTX 3070 Ti), a 9B model took approximately 52 seconds per line; a 4B model, approximately 36.

Measured: a 9B model answered 20 of 20 practice lines correctly; a 4B fine-tune scored 17 of 20 (the pass threshold). See `reference/calibration.md`.

## Agent-driven mode

If the local model runs inside an agent capable of executing shell commands, install this folder as a skill and request a self-check. The agent follows `SKILL.md`: detect the platform, ask whether to run the practice round, scan, judge dated lines, and produce the report.

## Installation

Clone or copy this repository into the agent's skills folder (`git clone https://github.com/40n14/agent-selfcheck-basic ~/.claude/skills/agent-selfcheck-basic`), for example `~/.claude/skills/agent-selfcheck-basic/`, `~/.codex/skills/`, `~/.dsh/skills/`, or `~/.agents/skills/`. Alternatively, place it anywhere and use the `run --api` command described above. Requires Python 3.8 or newer; no additional packages are needed.

## Privacy

Everything runs locally. The script reads only the files listed in `scripts/profiles.json` plus directories added by the user; it never opens paths containing names such as `secrets`, `private`, `diary`, `.env`, or `sessions` (or their Chinese equivalents); and it writes only under `~/.agent-selfcheck` (or a directory specified with `--out`). Lines that resemble keys or passwords are never sent to the model.

## Licence

MIT. See `LICENSE`.
