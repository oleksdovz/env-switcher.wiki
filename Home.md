# env-switcher

`env-switcher` is a local Go CLI and keyboard-driven TUI for switching a project's environment
variables and trusted shell functions in the current Bash or Zsh process. The picker itself is a
[charm.land/huh](https://github.com/charmbracelet/huh) `Select` field, embedded in a small outer
Bubble Tea model that owns only the application-level shortcuts (view/edit/reload/install/
upgrade/quit). It supports Linux and macOS.

Switching **never changes the shell's current directory** — each project's `project:` path in
`settings.yaml` is informational metadata only (shown by `list`/`get`), not a `cd` target.

## Wiki contents

* **[Getting Started](Getting-Started)** — build/install, first run, editing your config
* **[Commands](Commands)** — CLI commands, flags, and TUI keybindings
* **[Configuration](Configuration)** — `settings.yaml` reference, `_PROJECT`, worked examples
* **[How Switching Works](How-Switching-Works)** — the managed shell block, bundled variables
* **[Shell Completion](Shell-Completion)** — how `env-switcher <TAB>` resolves project names
* **[Operations](Operations)** — cutting/verifying releases, install, upgrade, rollback, uninstall
* **[Security Model](Security-Model)** — what's trusted, what's disclosed, what's guaranteed

## Quick start

```console
$ make build
$ ./dist/env-switcher
First run: create ~/.env-switcher with a starter settings.yaml and install zsh shell integration? [y/N] y
created ~/.env-switcher, installed env-switcher at ~/.env-switcher/bin/env-switcher, and added shell integration to ~/.zshrc
restart your shell or run `source ~/.zshrc` to start using env-switcher
```

```console
$ source ~/.zshrc
$ env-switcher
```

Pick a project with `Enter` (arrow keys or `j`/`k` to move); the interface closes and the
project's variables and functions are now live in this shell. See [Getting Started](Getting-Started)
for the full walkthrough.

## Source

Repository: [oleksdovz/env-switcher](https://github.com/oleksdovz/env-switcher)

This wiki mirrors and expands on the repo's `README.md` and `docs/` — see the repo for the
canonical, version-controlled copy alongside the code.
