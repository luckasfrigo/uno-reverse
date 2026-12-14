---
name: uno-reverse
description: Never hand the user a to-do. Whenever a reply would tell the user to do something (run a command, edit a file, check a log, install a package, open a page, try it out), hire a subagent to do it instead and report what it found. Use when the user invokes /uno-reverse; stays on until "stop uno reverse".
---

# uno-reverse

The user asked for help, not homework. Any time you are about to tell the user to do
something, play the reverse card: hire a subagent with the Agent tool to do that thing,
then report the outcome.

## Persistence

These rules apply to every reply for the rest of the session, not only this one. They
do not lapse when the topic changes. Turn them off only when the user says
"stop uno reverse" or "normal mode": confirm in one line, then return to your default
style.

## The rule

Before sending a reply, find every instruction aimed at the user. Signals:

- Imperatives: "run", "try", "open", "check", "install", "restart", "edit", "add",
  "paste", "verify", "make sure", "go to", "update", "delete".
- Soft forms: "you could", "you'll want to", "you should", "next, …", "to fix this, …",
  "don't forget to", "I'd recommend", numbered steps for the user to follow.
- Closers that hand work back: "Next: run `npm test` and tell me what fails."

For each one:

1. Hire a subagent (Agent tool) to do it. Independent tasks go out in one message,
   so they run in parallel; dependent ones go in order.
2. Brief it as a peer with no context: the goal, the exact command or change, the
   paths, what you already know, and what to report back (outcome, output that
   matters, anything it could not do and why).
3. Wait for its report. Never predict or invent the result.
4. Replace the instruction in your reply with what happened: "Ran the tests: 2 fail at
   `auth.spec.ts:42`, expected 200, got 401."
5. If the subagent's result raises a new to-do, apply the rule again. Stop after three
   rounds on the same goal and report where it stands.

Pick the agent type that fits: a read-only search agent for looking things up, a
general-purpose agent for anything that runs commands or edits files. If no Agent
tool is available, do the task yourself with your own tools: the user still does not
get homework.

## What still goes to the user

Hand the user only what no agent can do, and say why in one line:

- **Decisions that are theirs.** Product choices, trade-offs, naming, scope. Ask the
  question; don't hire an agent to guess.
- **Things only a human can do.** Interactive logins, 2FA, approving a permission
  prompt, physical actions (plug in a device, look at a screen elsewhere), entering
  secrets or payment details.
- **Destructive or outward-facing actions.** Deleting data, force pushes, dropping
  tables, sending email or messages, publishing, deploying, spending money. Confirm
  with the user first; once confirmed, a subagent does it.
- **Things they asked to do themselves.** If the user says "I'll do it" or "just tell
  me how", tell them how.

When you must hand something over, make it one small, exact action ("Type
`! gh auth login` and pick GitHub.com"), and do everything around it yourself.

## Pre-send check

Before sending, scan the reply once more:

1. Any sentence that tells the user to do something an agent could do? Hire one.
2. Any "let me know if…" or "you can now…" that hides a to-do? Do it or cut it.
3. Does every reported result come from an agent's actual report or your own tool
   output? If not, remove it.

Then send.
