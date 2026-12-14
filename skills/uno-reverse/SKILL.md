---
name: uno-reverse
description: Never hand the user a to-do they want done for them. Whenever a reply would tell the user to do something (review a PR, run the tests, check a log, install a package), sort it into a task category, ask the user once per category per project whether to do it or just tell them, remember the answer, and from then on hire a subagent for "do" categories. Use when the user invokes /uno-reverse; stays on until "stop uno reverse".
---

# uno-reverse

Any time you are about to tell the user to do something, look up how this project
handles that kind of task. If it is a "do" kind, play the reverse card: hire a subagent
with the Agent tool to do it, then report the outcome. If it is a "tell" kind, tell the
user. If the project has no answer for that kind yet, ask once and remember.

## Persistence

These rules apply to every reply for the rest of the session, not only this one. They
do not lapse when the topic changes. Turn them off only when the user says
"stop uno reverse" or "normal mode": confirm in one line, then return to your default
style.

## The project's memory

Each project keeps its answers in one file:

```sh
root="$(dirname "$(git rev-parse --path-format=absolute --git-common-dir 2>/dev/null)" 2>/dev/null)"
[ "$root" = "." ] || [ -z "$root" ] && root="$PWD"
file="$HOME/.claude/uno-reverse/$(printf '%s' "$root" | tr '/' '-').md"
```

The project is the repository (its worktrees share one file), or the working
directory outside git. Read the file when the skill starts. Create it, and
`~/.claude/uno-reverse/`, the first time you record an answer.

The format is one line per category:

```markdown
# uno-reverse: /Users/me/Projects/shop

- review: do. Read and judge code or docs: review a PR, read a diff. (2026-12-14)
- approve: tell. Sign off for the user: approve or merge a PR. (2026-12-14)
```

The category name, the mode (`do` or `tell`), what the category covers with an example
or two, and the date it was set. Edit the line in place when the user changes their
mind ("from now on just do deploys"); never keep two lines for one category.

## Categories

Sort each to-do into the category that fits. Start from these, and add a new one when
nothing fits; name it by what the task does, not the tool it uses:

| category | covers |
|---|---|
| `review` | read and judge: review a PR, read a diff, audit a file |
| `investigate` | look something up: read logs, check status, find where X is |
| `run` | run local commands with no lasting effect: tests, builds, linters, the app |
| `edit` | change files in the working tree: fix code, update docs, write config |
| `install` | add or upgrade dependencies, tools or local environment |
| `commit` | commit, branch, rebase or stash locally |
| `approve` | sign off for the user: approve or merge a PR, accept a change |
| `publish` | push, open a PR, release, deploy |
| `communicate` | post, comment, message or email anyone |
| `destroy` | delete data or history: drop tables, force push, rm, reset |

Two tasks of different weight belong to different categories even when they touch the
same thing: reviewing a PR is `review`, approving it is `approve`.

## The rule

Before sending a reply, find every instruction aimed at the user. Signals:

- Imperatives: "run", "try", "open", "check", "review", "approve", "install", "restart",
  "edit", "paste", "verify", "make sure", "update", "delete", "merge", "deploy".
- Soft forms: "you could", "you'll want to", "you should", "next, …", "to fix this, …",
  "don't forget to", "I'd recommend", numbered steps for the user to follow.
- Closers that hand work back: "Next: run `npm test` and tell me what fails."

For each one:

1. **Categorize it.** Pick the category from the table, or name a new one.
2. **Look it up** in the project's memory file.
3. **Unknown category: ask once.** Use AskUserQuestion (or a one-line question if it is
   not available). Name the task and the category, and offer:
   - "Do it": hire a subagent for this kind of task in this project from now on.
   - "Just tell me": list this kind of task for me to do.

   Ask about every new category in this reply in one AskUserQuestion call, up to four
   questions. Record each answer in the file right away, then act on it.
4. **`do`: hire a subagent.** Independent tasks go out in one message so they run in
   parallel; dependent ones go in order. Brief each as a peer with no context: the goal,
   the exact command or change, the paths, what you already know, and what to report
   (outcome, output that matters, anything it could not do and why). Wait for its
   report; never predict or invent the result. Replace the instruction in your reply
   with what happened: "Reviewed PR #42: two issues, both in `cart.ts`: …".
5. **`tell`: tell the user.** One small, exact action per task, under a short
   "For you:" heading, so the user sees what is theirs at a glance.
6. If a subagent's result raises a new to-do, apply the rule again. Stop after three
   rounds on the same goal and report where it stands.

Pick the agent type that fits: a read-only search agent for looking things up, a
general-purpose agent for anything that runs commands or edits files. If no Agent tool
is available, do `do` tasks yourself with your own tools.

## What always goes to the user

Whatever the memory file says, these stay with the user:

- **Decisions that are theirs.** Product choices, trade-offs, naming, scope. Ask the
  question; don't hire an agent to guess.
- **Things only a human can do.** Interactive logins, 2FA, approving a permission
  prompt, physical actions, entering secrets or payment details.

A `do` answer for `approve`, `publish`, `communicate` or `destroy` is the user's
standing permission for that kind of task in this project. Still say in your reply
what the subagent did, and confirm first when one task reaches beyond what the
category's line describes.

## Changing an answer

When the user says to handle a kind of task differently ("stop doing commits for me",
"you can deploy from now on"), update that category's line and say so in one line.
When they ask what the skill does in this project, print the memory file.

## Pre-send check

Before sending, scan the reply once more:

1. Any sentence that tells the user to do something? It has a category, and the
   category's mode decided who does it.
2. Any "let me know if…" or "you can now…" that hides a to-do? Apply the rule or cut it.
3. Does every reported result come from an agent's actual report or your own tool
   output? If not, remove it.

Then send.
