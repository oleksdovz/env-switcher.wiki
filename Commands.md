# Commands

## CLI

| Tool | Command | Argument | What it does |
|------|---------|----------|---------------|
| `env-switcher` | *(none)* | | Open the interactive project picker |
| `env-switcher` | *(none)* / `--select` | `<project>` | Switch directly to `<project>`, no TUI |
| `env-switcher` | `list` / `ls` / `--list` | | List configured projects |
| `env-switcher` | `get` / `--get` | `<project>` | Show one project's resolved configuration |
| `env-switcher` | `edit` / `--edit` | `[project]` | Open `settings.yaml` in `$VISUAL`/`$EDITOR` |
| `env-switcher` | `validate` / `--validate` | | Validate `settings.yaml` |
| `env-switcher` | `reload` / `--reload` | | Re-validate `settings.yaml` non-interactively |
| `env-switcher` | `view` / `--view` | | Show the complete `settings.yaml`, after confirmation |
| `env-switcher` | `install` / `--install` | | Install or update shell integration |
| `env-switcher` | `rollback` / `--rollback` | | Restore the previous shell profile backup |
| `env-switcher` | `uninstall` / `--uninstall` | | Remove the managed shell integration |
| `env-switcher` | `upgrade` / `--upgrade` | | Install the latest compatible release |
| `env-switcher` | `version` / `--version` | | Print build metadata |
| `env-switcher` | `help` / `--help` | | Show usage |

`<project>` is required, `[project]` optional. Every `--flag` form is fully equivalent to its
bare-word command (with the same argument, where one applies), so the installed shell function can
forward `"$@"` regardless of which style was typed — e.g. `env-switcher get dev` and
`env-switcher --get dev` do exactly the same thing.

Only `Enter` in the TUI, and `env-switcher <project>`/`--select` at the CLI, ever activate a
project — every other command, including `--help` and `upgrade`, is read-only with respect to the
current shell (see [How Switching Works](How-Switching-Works)).

## TUI keybindings

| TUI key | Alternative | Action |
|---------|-------------|--------|
| `Enter` | | Confirm the focused selection |
| `F2` | `v` | View the complete settings file, after confirmation |
| `F3` | `e` | Edit settings in `$VISUAL`/`$EDITOR` |
| `F4` | `r` | Reload/re-validate |
| `F5` | `i` | Install or update shell integration |
| `F6` | | Upgrade `env-switcher` |
| `F10` | `q` | Exit without activating anything |

## Confirmations

`install`, `rollback`, `uninstall`, and `upgrade` show what they're about to do (shell, profile,
executable path; current/latest version) and ask for confirmation before changing anything — pass
`--yes` (`-y` also works for `upgrade`) to skip the prompt for scripted use.

## Unconfigured project name

Switching to a name that isn't configured lists what actually is, instead of a bare "not
configured":

```text
⚠ project "stagng" is not configured

Configured projects:
  - dev
  - prod
  - staging

Run `env-switcher list` (or `ls`) to see this list again.
```

See also: [Configuration](Configuration) for `settings.yaml`, [Shell Completion](Shell-Completion)
for `env-switcher <TAB>`.
