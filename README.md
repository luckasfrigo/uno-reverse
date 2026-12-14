# uno-reverse

A Claude Code skill. Whenever Claude is about to tell you to do something ("run the
tests", "check the logs", "install this"), it hires a subagent to do it instead and
tells you what happened.

You still get asked for what only you can do: decisions, interactive logins, secrets,
and confirmation before anything destructive or outward-facing.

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
