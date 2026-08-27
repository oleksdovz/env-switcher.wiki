# Getting Started

## Build and validate

`make check` runs everything CI does, in order (format check, vet, test, race test, then build to
`dist/env-switcher`):

```bash
make check
```

Or individually:

| Target | Equivalent | What it does |
|--------|------------|---------------|
| `make fmt` | `test -z "$(gofmt -l .)"` | Fails if any file isn't `gofmt`-formatted |
| `make vet` | `go vet ./...` | Static analysis |
| `make test` | `go test ./...` | Unit and integration tests |
| `make race` | `go test -race ./...` | Same tests, with the race detector |
| `make build` | `go build -trimpath -o dist/env-switcher ./cmd/env-switcher` | Builds to `dist/env-switcher` |

Without `make`, run the right-hand column's `go` commands directly — `dist/` isn't required to
exist first; `go build -trimpath -o env-switcher ./cmd/env-switcher` (no `dist/` prefix) works
just as well if you'd rather have the binary in the repo root.

## First run

1. Build (or download) the binary, then just run it — with no arguments, so it opens the TUI:

   ```console
   $ make build
   $ ./dist/env-switcher
   First run: create ~/.env-switcher with a starter settings.yaml and install zsh shell integration? [y/N] y
   created ~/.env-switcher, installed env-switcher at ~/.env-switcher/bin/env-switcher, and added shell integration to ~/.zshrc
   restart your shell or run `source ~/.zshrc` to start using env-switcher
   ```

2. Reload your shell (`source ~/.zshrc`, or open a new terminal), then run it again — this time
   through the installed `env-switcher` shell function, with the starter config's three example
   projects (non-functional placeholder credentials) ready to pick from:

   ```console
   $ source ~/.zshrc
   $ env-switcher
   ```

   Pick one with `Enter` (arrow keys / `j`/`k` to move); the interface closes and the project's
   variables and functions are now live in this shell. `env-switcher list` (or tab-completion,
   `env-switcher <TAB>`) shows what's configured without opening the picker.

3. Edit `~/.env-switcher/settings.yaml` to replace the starter projects with your own —
   `env-switcher edit` opens it in `$VISUAL`/`$EDITOR` — following the worked examples in
   [Configuration](Configuration).

## What the bare run actually does

What that first bare run does depends on the machine's state:

| Situation | Result |
|-----------|--------|
| Nothing installed yet at `~/.env-switcher/bin/env-switcher` | Asks once (shown above) before creating anything; declining runs that one invocation only, installing nothing |
| Something already installed there, but you ran a *different* copy (e.g. a freshly downloaded update) | No prompt — silently refreshes the installed binary and the shell block if its template changed, exactly like `env-switcher install` |
| Running through the already-installed shell function (the normal day-to-day case) | Neither of the above — it just opens the TUI |

You can also do all of this explicitly at any time: `env-switcher install --shell bash` (or
`--shell zsh`), `env-switcher rollback`, `env-switcher uninstall` — see [Operations](Operations).

## Next steps

* [Commands](Commands) — the full CLI/TUI reference
* [Configuration](Configuration) — `settings.yaml`, `_PROJECT`, and worked examples
* [How Switching Works](How-Switching-Works) — what installation adds to your shell profile
