# How Switching Works

## The managed shell block

Installation adds a managed block (between `# >>> env-switcher managed block v1 >>>` and a
matching `<<<` line) to `.bashrc`/`.zshrc`. A fresh install doesn't just append it at the very end
of the file: it's inserted a few lines *before* the end, so anything the file's own last few
lines do (a prompt theme finalization, a final tool's `eval "$(... init)"`, ...) keeps running
after this block, not before it. Re-running `install` afterward always updates the block exactly
where it already is.

The block itself — shown here in full, since it's genuinely everything that gets added, not an
excerpt — defines the `env-switcher` function and its tab-completion (see
[Shell Completion](Shell-Completion)):

```bash
#env-switcher
env-switcher() {
  local __env_switcher_status __env_switcher_payload="$HOME/.env-switcher/current-env"
  rm -f "$__env_switcher_payload"
  __ENV_SWITCHER_TARGET_SHELL=bash "$HOME/.env-switcher/bin/env-switcher" "$@"
  __env_switcher_status=$?
  [ -f "$__env_switcher_payload" ] && source "$__env_switcher_payload"
  _env_switcher_register_completion
  return $__env_switcher_status
}

_env_switcher_completion() {
  local cur envs
  if command -v yq >/dev/null 2>&1 && [ -r "$HOME/.env-switcher/settings.yaml" ]; then
    envs=$(yq -r '.envs | keys | .[]' "$HOME/.env-switcher/settings.yaml" 2>/dev/null)
  fi
  if [ -z "$envs" ] && [ -r "$HOME/.env-switcher/settings.yaml" ] && [ -x "$HOME/.env-switcher/bin/env-switcher" ]; then
    envs=$("$HOME/.env-switcher/bin/env-switcher" list 2>/dev/null | cut -f1)
  fi
  [ -n "$envs" ] || return 0
  cur=${COMP_WORDS[COMP_CWORD]}
  COMPREPLY=($(compgen -W "$envs" -- "$cur"))
}

_env_switcher_register_completion() {
  complete -F _env_switcher_completion env-switcher
}

_env_switcher_register_completion
```

(Zsh's is the same shape, using `compdef`/`compadd` in place of `complete`/`COMPREPLY` — see
[Shell Completion](Shell-Completion) for why it's laid out this way.)

## What a switch actually does

Selecting a project (through the TUI, `env-switcher <project>`, or `env-switcher --select
[project]`) resolves the effective variables, shell functions, and shell-cmd hooks, then writes
them as a plain shell script to `~/.env-switcher/current-env` (mode `0600`). Those are the only
three actions that ever write it.

The wrapper clears that file *before* every invocation and only `source`s it afterward if the
invocation just rewrote it — so a switch defines the functions and exports the variables (never
changing directory, never removing anything a previously active project set — each switch only
ever adds/overwrites the newly selected project's own definitions on top of whatever the shell
already has), while every other command (`--help`, `list`, `get`, `version`, `validate`, `reload`,
`view`, `edit`, `install`, `upgrade`, `rollback`, `uninstall`) leaves the running shell exactly as
it was, even if an earlier switch in that session left something at `current-env`.

There's no snapshot/rollback within a switch either: if one name fails to apply (e.g. it's already
`readonly` in your shell), the shell reports its own error for that one statement and everything
else in the file still applies. If a switch attempt fails to resolve at all, nothing is written,
so the wrapper has nothing to source and the shell is left exactly as it already was.

## Bundled environment variables

Besides whatever your own `env-vars` define, every switch exports a couple of variables
env-switcher manages itself:

| Variable | Set by | Value | Reserved? |
|----------|--------|-------|-----------|
| `_PROJECT` | Every switch | `envs.<name>.project`, expanded (`~`, `$HOME`, `${HOME}`) and resolved to a clean absolute path | Soft — declaring it yourself in `env-vars` is accepted (existing configs keep loading), but env-switcher always overwrites it at switch time; never an error |
| `__ENV_SWITCHER_ACTIVE_PROJECT` | Every switch | The name of the project just activated (e.g. `dev`) | Hard — the entire `__ENV_SWITCHER_` prefix is rejected by `validate` for any `env-vars`/`shell-functions` name |
| `__ENV_SWITCHER_TARGET_SHELL` | The installed shell function, before it calls the binary | `bash` or `zsh` | Hard — internal wrapper→binary plumbing; never exported into your shell, nothing to reference from your own config |

- **`_PROJECT`** is available, quoted, wherever your config runs: as `$_PROJECT`/`${_PROJECT}` in
  `env-vars` values (substituted the same controlled way `$HOME`/`${HOME}` is — no shell, no
  `eval`), and as an ordinary exported shell variable inside `shell-functions` bodies and
  `shell-cmd`:

  ```yaml
  shared:
    shell-functions:
      cd_project: |
        cd "$_PROJECT"

  envs:
    dev:
      project: $HOME/projects/dev
      env-vars:
        KUBECONFIG: $HOME/.kube/config
        CODEX_HOME: $_PROJECT/.codex
        CODEX_SQLITE_HOME: $_PROJECT/.codex/sqlite
  ```

- **`__ENV_SWITCHER_ACTIVE_PROJECT`** is exported after your own functions/variables and before
  `shell-cmd` runs, so a hook can tell which project just activated:

  ```yaml
  shared:
    shell-cmd: |
      printf 'env-switcher: activated %s\n' "$__ENV_SWITCHER_ACTIVE_PROJECT"
  ```

- **`__ENV_SWITCHER_TARGET_SHELL`** never reaches the interactive shell at all — it's a
  single-command-scoped assignment (`__ENV_SWITCHER_TARGET_SHELL=bash
  "$HOME/.env-switcher/bin/env-switcher" "$@"`, not `export`) that exists only for the duration of
  that one binary invocation, telling the CLI which shell's rendering rules to use for that run. It
  shows up in the managed block above, but there's nothing to configure or read from it — it's not
  a variable your `env-vars`/`shell-functions` interact with.

Both `_PROJECT` and the `__ENV_SWITCHER_` prefix are checked at `validate` time, not only at
switch time — see `specs/001-env-switching/contracts/settings-schema.md` in the repo.

See also: [Configuration](Configuration), [Security Model](Security-Model).
