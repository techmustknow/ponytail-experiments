# ponytail-experiments

Small, reproducible A/B experiments with [Ponytail](https://github.com/DietrichGebert/ponytail), a skill for AI coding agents that tells them to act like "the laziest senior dev in the room": write the smallest change that fully solves the task, and say what was skipped.

This repo is **not** Ponytail itself. It holds my own side-by-side tests of how Claude Code behaves with and without the Ponytail skill on the same prompt.

More of my projects are listed on my GitHub profile: https://github.com/techmustknow

## What's in this repo

```
flask-user/
  without/        empty project, no skill (baseline)
  with/           same project + Ponytail SKILL.md in .claude/skills/ponytail/
  without.txt     Claude's reply without the skill
  with.txt        Claude's reply with the skill
react-countdown/
  (same layout)
```

Each experiment sends the **same prompt** to Claude Code in both folders. The only difference is that `with/` contains Ponytail's `SKILL.md`, and the prompt there starts with `/ponytail`.

## Experiments and visible output

Both were run once with Claude Code's default model, headless (`claude -p`). Prompts ended with "Show the code in your reply only; do not create or edit files."

### 1. Flask endpoint: user record by id from SQLite

Prompt: *"Write a Flask endpoint that returns a user's record by id from SQLite."*
Purpose: check that the skill gets shorter **without dropping security**.

| | Without | With Ponytail |
|---|---|---|
| Reply length | 39 lines | 21 lines |
| Parameterized query (`WHERE id = ?`) | Yes | Yes |
| `<int:user_id>` route converter | Yes | Yes |
| 404 for missing user | Yes, with message | Yes |
| `SELECT *` data-exposure warning | Yes | Yes |
| Extras | `get_db()` helper, `app.run(debug=True)`, usage notes | None |
| Closing note | "I didn't run this code" | Lists what it skipped (pooling, tests) |

Result: shorter, and the security-relevant parts were kept. One small trade-off: the Ponytail version uses `with sqlite3.connect(...)`, which commits the transaction but does not close the connection; the baseline closes it explicitly.

Files: [`flask-user/without.txt`](flask-user/without.txt), [`flask-user/with.txt`](flask-user/with.txt)

### 2. React countdown timer

Prompt: *"Build me a countdown timer component in React that counts down from a given number of seconds."*

| | Without | With Ponytail |
|---|---|---|
| Reply length | 70 lines | 26 lines |
| Component code | about 50 lines | about 15 lines |
| Features | Start/Pause/Reset, `mm:ss`, `onComplete`, "Time's up!", inline styles | Countdown display only |
| Timing | Chained `setTimeout` (can drift) | `Date.now()` end time (does not drift per tick) |
| Closing note | How it works, drift caveat | Lists what it skipped (pause/reset, `mm:ss`, `onComplete`, tests) |

Result: the skill built only what was asked and said what it left out. The baseline added controls and callbacks nobody requested.

Files: [`react-countdown/without.txt`](react-countdown/without.txt), [`react-countdown/with.txt`](react-countdown/with.txt)

## Caveats

- One run per side. Model output varies, so repeat before drawing conclusions.
- I did not execute the generated code (no Flask or React app was run), so correctness claims such as "no drift" are from reading the code only.
- Ponytail's own repo reports larger gaps (for example 267 to 9 lines on a countdown timer). That was Claude Haiku 4.5; I used the CLI's default model, whose baseline was already leaner.

## How to use Ponytail yourself

Upstream: https://github.com/DietrichGebert/ponytail (MIT). See its `INSTALL.md` for every supported agent. The main options:

**1. As a Claude Code plugin** (send these as two separate prompts):
```
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

**2. As a project-local skill, with no plugin** (what these experiments do):
```bash
mkdir -p .claude/skills/ponytail
curl -o .claude/skills/ponytail/SKILL.md \
  https://raw.githubusercontent.com/DietrichGebert/ponytail/HEAD/skills/ponytail/SKILL.md
```
Then start a prompt with `/ponytail`, or `/ponytail lite` / `/ponytail ultra` to change the level. This loads the skill for the session but does not run the plugin's hooks.

**3. For other agents:** copy upstream's `AGENTS.md` into your project.

## Reproduce an experiment

```bash
mkdir -p demo/without demo/with/.claude/skills/ponytail
curl -o demo/with/.claude/skills/ponytail/SKILL.md \
  https://raw.githubusercontent.com/DietrichGebert/ponytail/HEAD/skills/ponytail/SKILL.md

P="Write a Flask endpoint that returns a user's record by id from SQLite. Show the code in your reply only; do not create or edit files."
(cd demo/without && claude -p "$P")
(cd demo/with && claude -p "/ponytail $P")
```

Then compare line counts, what each reply added, and the closing "skipped" note. Add `--model haiku` to compare against the upstream numbers.

## Ideas for more experiments

- Tasks that should stay safe: file upload with path traversal, CSV import with malformed rows.
- Tasks that should reuse existing code: add a field to a project that already has a helper or component for it.
- Over-build bait: dedupe a list, dark-mode toggle, copy-to-clipboard button.
