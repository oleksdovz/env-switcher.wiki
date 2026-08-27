# Shell Completion

Tab-completing a project name (`env-switcher <TAB>`) is part of the same managed block `install`
adds — there's no separate command or flag to turn it on. It's implemented entirely in the shell
template (Bash's `complete -F` / Zsh's `compdef`+`compadd`), not in the Go binary: **there is no
"generate completions" subcommand**. Every completion attempt reads the current environment names
fresh:

1. **Preferred**: [`yq`](https://github.com/mikefarah/yq) v4 reads `settings.yaml` directly —
   `yq -r '.envs | keys | .[]' ~/.env-switcher/settings.yaml` — no other process involved.
2. **Fallback**, only if `yq` isn't installed (or produced nothing usable): the installed
   `env-switcher` executable itself, invoked directly as `env-switcher list` — never through the
   `env-switcher()` wrapper function, so this can't source `current-env`, activate a project, or
   run any configured `shell-cmd`/`shell-function`; `list` is already a plain, read-only,
   non-switching command on its own. This fallback only runs once `settings.yaml` already exists,
   specifically so a bare TAB press can never have the side effect of creating one (`list`, like
   most commands, auto-bootstraps a starter file the first time anything runs on a machine with
   none yet — appropriate for a command the user typed, not for a completion attempt).

Every one of these degrades to **no candidates and no error**, never a broken prompt: `yq` not
installed, `env-switcher` not installed, no `settings.yaml` yet, an empty `envs:` map, or invalid
YAML. Completion never shells out to anything beyond `yq`/the `env-switcher` binary itself, and
project names starting with `-` are handled correctly (`compadd --` / `compgen -- "$cur"`) rather
than being mistaken for options.

## Two implementation details

- **The completion function is defined at the top level of the profile, not nested inside
  `env-switcher()`.** A function defined only inside another function doesn't exist yet — to Bash's
  `complete` or Zsh's `compdef` — until that outer function has actually run once. Nesting it would
  mean completion only starts working *after* the first `env-switcher` invocation in a session,
  which is exactly the bug this avoids.
- **The registration (`complete -F ...` / `compdef ...`) is re-asserted at the end of every
  `env-switcher()` call, not just once at shell startup.** In Zsh specifically, a configured
  `shell-cmd` that calls `compinit` again — a common way to (re)load some other tool's completions
  right after a switch — wipes Zsh's *entire* completion registry, not just entries added since the
  last `compinit`, silently losing this binding along with everything else. Re-registering after
  every invocation is cheap (no process spawned) and self-heals regardless of what caused the loss,
  so completion doesn't stop working after being used a second time.

See the full managed block in [How Switching Works](How-Switching-Works).
