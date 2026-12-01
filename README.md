# Codex config

The repo **is** `~/.codex`. `.gitignore` is deny-by-default: only
`config.portable.toml` is tracked. Auth, sessions, databases, plugins, skills and
the live `config.toml` are never tracked.

## Rules

Global instructions live in [`yaq1n0/agent-rules`](https://github.com/yaq1n0/agent-rules);
`~/.codex/AGENTS.md` is a symlink to its `RULES.md`. Settings here follow its
[`PRINCIPLES.md`](https://github.com/yaq1n0/agent-rules/blob/main/PRINCIPLES.md):
track only actual preferences, leave everything else at the default.

## Config

Codex reads `config.toml`, which it also writes machine-specific state into, so it
isn't tracked. `config.portable.toml` holds the portable preferences: copy a setting
into it by hand when it changes.

## Restore

```sh
cd ~/.codex && git init && git remote add origin https://github.com/yaq1n0/.codex.git
git fetch origin && git checkout -f -B main origin/main
cp config.portable.toml config.toml   # if config.toml exists, prepend these keys instead
```

Then set up the rules symlink from [`agent-rules`](https://github.com/yaq1n0/agent-rules#setup).
