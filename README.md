# agent-selfcheck-basic

[中文说明](README.zh-CN.md)

A read-only self-check of an AI agent's setup, made for **small local models**. It looks at the instruction files, memory notes, skills, scheduled tasks and settings of the agents on your machine (Claude Code, Codex, Gemini CLI, Cursor, OpenCode, Windsurf, DeepSeek Harness and the shared `~/.agents` folder) and writes a report. It changes nothing.

This is the basic edition of [agent-selfcheck](https://github.com/40n14/agent-selfcheck). Both use the same script. The difference is the instructions: this edition keeps them short (about 3 KB instead of 11 KB) so that a model with a small context window can follow them, and it stops at what a small model does reliably.

| | basic | full |
|---|---|---|
| Script's own checks: broken paths, index gaps, duplicates, oversized files, leftovers | yes | yes |
| Model judges old dated lines (one word each) | yes | yes |
| Model reads whole files and compares them | no | yes |
| Fixes prepared on copies for a person to review | no | yes |

## The easy way: let the script drive the model

Start your model behind an OpenAI-style API on this machine, then run one command:

```
python scripts/selfcheck.py run --api http://127.0.0.1:5001/v1 --model "<model name>" --lang en
```

On Windows use `py` instead of `python`. The script scans your setup, puts each old dated line to the model as a one-word question, and writes `report.md`. The model never sees anything but those lines.

The skill was calibrated with DeepSeek flash 1017. A small model may judge less reliably, so you can test it first by adding `--probe`: a practice round of 20 sample lines (10 to 20 minutes on a small model). It is optional and off by default; the result is stored under the `--model` name and reused for 90 days. Without it the model's answers are used untested, and the report says so.

Common addresses:

| Server | Address |
|---|---|
| KoboldCpp | `http://127.0.0.1:5001/v1` |
| llama.cpp server | `http://127.0.0.1:8080/v1` |
| Ollama | `http://127.0.0.1:11434/v1` |
| LM Studio | `http://127.0.0.1:1234/v1` |

- The address must be on this machine, because lines from your notes are sent to it. To use another machine, add `--allow-remote` yourself.
- If the server needs a key, put it in an environment variable and pass the variable's *name*: `--api-key-env MY_KEY_VAR`.
- Models that think before answering need room. The default is 3000 tokens per answer, raised automatically when a reply is cut off. A 9B model on a laptop GPU (RTX 3070 Ti) took about 52 seconds per line, a 4B model about 36.

Measured: a 9B model answered 20 of 20 practice lines correctly, a 4B fine-tune 17 of 20 (the pass line). See `reference/calibration.md`.

## The other way: the model runs the commands

If your local model works inside an agent that can run shell commands, install this folder as a skill and ask it to "run a self-check". It follows `SKILL.md`: detect, ask you whether to run the practice round, scan, judge dated lines, report.

## Install

Clone or copy this repository into your agent's skills folder (`git clone https://github.com/40n14/agent-selfcheck-basic ~/.claude/skills/agent-selfcheck-basic`), for example `~/.claude/skills/agent-selfcheck-basic/`, `~/.codex/skills/`, `~/.dsh/skills/` or `~/.agents/skills/`. Or keep it anywhere and use the `run --api` command above. Requires Python 3.8 or newer; no packages to install.

## Privacy

Everything runs locally. The script reads only the files listed in `scripts/profiles.json` plus folders you add, never opens names such as `secrets`, `private`, `diary`, `.env` or `sessions`, and writes only under `~/.agent-selfcheck` (or a folder you give with `--out`). Lines that look like keys or passwords are never shown to the model.

## Licence

MIT. See `LICENSE`.
