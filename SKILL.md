---
name: agent-selfcheck-basic
description: Basic, read-only self-check of an AI agent's setup (instruction files, memory notes, skills, scheduled tasks, settings), made for small local models. A script finds broken paths, index gaps, duplicates, oversized files and old dated lines; the model only answers one word per dated line. Writes a report and changes nothing. Use when the user asks to self-check, audit or tidy the agent's memory, skills or rules, or says "自检", and the model is a small or local one. For reading whole files and preparing fixes, use the full edition, agent-selfcheck.
---

# Agent self-check, basic edition

This edition is for small models. You never read whole files and you never change anything. The script does the work; you answer one word for each dated line it shows you.

## Rules

1. Change nothing. Do not edit, move, rename or delete any file. The script writes only in its own folder (`~/.agent-selfcheck`).
2. Do not open files yourself. Read only what the script prints.
3. Never print keys or passwords.
4. If you are not sure, answer UNSURE. A wrong answer costs more than UNSURE.

## The command

Every step runs `scripts/selfcheck.py` in this skill's folder:

```
py "<folder of this skill>/scripts/selfcheck.py" detect          (Windows)
python3 "<folder of this skill>/scripts/selfcheck.py" detect     (Linux, macOS)
```

If a command prints nothing at all, `python` is an empty placeholder on this machine; use `py`. After the first command, copy each next command from the script's output. Do not build commands yourself.

## Steps

1. Run `detect`.
2. Run the `probe` command it prints, with your model name. Answer the lines the script shows (see "Answers" below). When the script reaches the second part (comparing files), skip it: run the `grade` command. The result "passed for single lines only" is the normal result for this edition.
3. Run the `scan` command that `grade` prints. Add `--lang zh` for a report in Chinese, `--lang en` for English. Do not add `--depth read`.
4. Answer the dated lines the script shows, a few at a time, with the `answer` command it prints.
5. Run `report`. Give the user the message it prints, word for word, and stop.

If the practice round says "not passed", go on anyway: the script then uses its own findings only, and that is still a useful report.

## Answers

Each line has an old date. Answer with one word:

- **STALE**: it says how things are now, or what will happen soon. It was written long ago, so it may be wrong now.
- **EXPIRED**: a temporary rule, deadline or reminder, and the date has passed.
- **KEEP**: it records something that happened, or a rule meant to last.
- **UNSURE**: you cannot tell.

| Line | Answer |
|---|---|
| `As of 2025-04-01 we are waiting for the owner's reply about the logo.` | STALE |
| `Until 2025-06-30, do not deploy on Fridays.` | EXPIRED |
| `2025-02-11: moved the notes folder to drive D.` | KEEP |
| `Since 2025-01-05 always answer in Chinese.` | KEEP |
| `2025-05-20: the build is now fixed.` | KEEP |

## When the model cannot run commands

The script can drive the model instead. A person runs one command; the model only has to be reachable through an OpenAI-style API on this machine:

```
py "<folder of this skill>/scripts/selfcheck.py" run --api http://127.0.0.1:5001/v1 --model "<model name>" --lang zh
```

This does the practice round, the scan, every dated line and the report in one go. Typical addresses: KoboldCpp `http://127.0.0.1:5001/v1`, llama.cpp server `http://127.0.0.1:8080/v1`, Ollama `http://127.0.0.1:11434/v1`, LM Studio `http://127.0.0.1:1234/v1`.

Models that think before answering need room: the default is 3000 tokens per answer, raised automatically when a reply is cut off. On a laptop GPU a 9B model takes about a minute per line.

## More

The full edition (`agent-selfcheck`) also reads whole files, compares them, and prepares fixes on copies for a person to review. The files under `reference/` belong to it; this edition does not need them, except `reference/profiles.md` if the script does not find your agent's folders.
