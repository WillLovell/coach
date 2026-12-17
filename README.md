# coach

A Claude skill that coaches people who are **new to coding with AI** — whether
they're starting from scratch or working in a project they don't fully
understand (code they inherited, generated with AI, or half-built and got lost
in).

It makes Claude act as a patient guide that:

- **acts instead of interviewing** — does the next real step and shows the result;
- **leads with substance** and **keeps it short**;
- stays **grounded, not gushy**;
- teaches good habits in the flow — save your work, change one small thing and
  check, read the error (it's a clue, not a scolding);
- works safely in code you don't understand — back up before editing, change one
  thing at a time, and explain the code back to you.

## What's here

- `SKILL.md` — the skill itself (instructions + trigger description)
- `references/common-stumbles.md` — a field guide to specific beginner moments
  (the blank terminal, the first error, lost work, …), loaded on demand
- `evals/` — the test cases used to check the skill's behaviour

## Install

Place this folder in your Claude skills directory so you have
`~/.claude/skills/coach/SKILL.md`, or upload the packaged `.skill` file wherever
you manage your skills.

## Install from GitHub (Claude Code)

Quickest, in a Claude Code session (Claude Code 2.1.275+):

```
/plugin install coach --marketplace WillLovell/coach
```

Or the two-step way (any version):

```
/plugin marketplace add WillLovell/coach
/plugin install coach@coach-marketplace
```

Or from a terminal:

```
claude plugin marketplace add WillLovell/coach
claude plugin install coach@coach-marketplace
```

Then invoke it with `/coach:coach`, or just ask for coaching (it also loads
automatically when someone is new to coding). If it doesn't appear right away,
run `/reload-plugins` or start a new session.

Prefer a plain skill (no plugin)? Clone this repo into your skills directory
instead, so you have `~/.claude/skills/coach/SKILL.md` — then it's just `/coach`.
