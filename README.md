# uno-reverse

<p align="center">
  <img src="assets/uno-reverse.svg" alt="A red reverse card" width="160">
</p>

A Claude Code skill. Whenever Claude is about to tell you to do something ("review
this PR", "run the tests", "approve the merge"), it sorts the task into a category
(`review`, `run`, `approve`, `publish`, …) and checks how you want that kind of task
handled in this project:

- **do**: it hires a subagent to do it and tells you what happened.
- **tell**: it lists it for you under "For you:".

The first time a category comes up in a project, it asks you once and remembers.
Answers live in `~/.claude/uno-reverse/<project path>.md`, one line per category,
shared by the repository's worktrees. Say "from now on, just do deploys" to change one.

Decisions that are yours, logins, 2FA and secrets always come back to you.

## Install

As a plugin, from this checkout:

```sh
claude plugin marketplace add /path/to/uno-reverse
claude plugin install uno-reverse@uno-reverse
```

Or as a plain skill:

```sh
mkdir -p ~/.claude/skills
cp -r skills/uno-reverse ~/.claude/skills/
```

## Use

Type `/uno-reverse` in a session. It stays on until you say "stop uno reverse".
