# Codex config

The repo **is** `~/.codex`. `.gitignore` is deny-by-default: only `AGENTS.md` and
`config.portable.toml` are tracked. Auth, sessions, databases, plugins, skills and
the live `config.toml` are never tracked.

## Principles

Rules files (`CLAUDE.md` / `AGENTS.md`):
- **Positive.** State what you want, not what you don't.
- **Concise.** As few words as carry the rule.
- **Durable.** Encode ways of working every model should follow.
- **Model-agnostic.** Every rule holds for any model.

Settings track only actual preferences; everything else stays at the default.
`CLAUDE.md` (`.claude` repo) and `AGENTS.md` (`.codex` repo) are identical — change both together.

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
