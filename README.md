# Portable Codex configuration

This repository backs up only portable personal Codex preferences. It deliberately
excludes credentials, conversations, generated state, machine-specific paths, and
workspace-owned instructions.

## How it works

Codex reads its live user configuration from `~/.codex/config.toml`.
`config.portable.toml` is a backup template maintained by this repository; Codex
does not read it automatically.

The live `config.toml` is ignored because Codex also writes machine-specific and
generated settings into it. When a portable preference changes, manually copy
only that setting into `config.portable.toml`, review the diff, and commit it.

```sh
git -C ~/.codex diff
git -C ~/.codex add config.portable.toml
git -C ~/.codex commit -m "Update portable Codex configuration"
```

## Restore

On a fresh Codex installation where `config.toml` does not yet exist:

```sh
cp ~/.codex/config.portable.toml ~/.codex/config.toml
```

If `config.toml` already exists, merge the portable settings into it instead of
overwriting it.

## Exclusions

Do not add `auth.json`, the live `config.toml`, sessions, history, logs, databases,
caches, plugins, skills, pets, or temporary files. `AGENTS.md` is also excluded so
workspace or bootstrap instruction policy retains a single owner.

Configuration reference:
<https://learn.chatgpt.com/docs/config-file/config-basic>
