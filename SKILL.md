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
2. Ask the user about the practice round. Say: this skill was calibrated with DeepSeek flash 1017; a small model may judge less reliably; a practice round of 20 sample lines (some minutes, nothing of theirs is read) would show how well you do. Do you want it first? Wait for the answer.
   - **No** (or the user does not care): go to step 3.
   - **Yes:** run the `probe` command `detect` printed, with your model name. Answer the lines the script shows (see "Answers" below). When the script reaches the second part (comparing files), skip it: run the `grade` command. "Passed for single lines only" is the normal result for this edition. If it says "not passed", go on anyway: the check then uses the script's findings only, which is still a useful report.
3. Run the `scan --model` command (`detect` printed it; after a practice round use the one `grade` printed). Add `--lang zh` for a report in Chinese, `--lang en` for English. Do not add `--depth read`.
4. Answer the dated lines the script shows, a few at a time, with the `answer` command it prints.
5. Run `report`. Give the user the message it prints, word for word, and stop.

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

This does the scan, every dated line and the report in one go. Add `--probe` to run the practice round first (20 sample lines; on a small model 10 to 20 minutes): the skill was calibrated with DeepSeek flash 1017, and the round shows whether a smaller model's answers can be used. Without it the model's answers are used untested, and the report says so. A result already stored for the same `--model` name in the last 90 days is reused. Typical addresses: KoboldCpp `http://127.0.0.1:5001/v1`, llama.cpp server `http://127.0.0.1:8080/v1`, Ollama `http://127.0.0.1:11434/v1`, LM Studio `http://127.0.0.1:1234/v1`.

Models that think before answering need room: the default is 3000 tokens per answer, raised automatically when a reply is cut off. On a laptop GPU a 9B model takes about 52 seconds per line.

## More

The full edition (`agent-selfcheck`) also reads whole files, compares them, and prepares fixes on copies for a person to review. The files under `reference/` belong to it; this edition does not need them, except `reference/profiles.md` if the script does not find your agent's folders.
