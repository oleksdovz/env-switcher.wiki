# Configuration

The authoritative file is `~/.env-switcher/settings.yaml`, stored with mode `0600` under a `0700`
directory. Schema version 1 supports shared and per-project variables and shell functions; project
definitions override shared definitions with the same name.

Use the starter file (created on first run) as the canonical example. Values are literal:
env-switcher performs no shell, command, or glob expansion in values, and no arbitrary variable
expansion — with two narrow, specific exceptions, both handled in Go, never by invoking a shell or
`eval`:

- `project` supports a leading `~`/`~/` and any `$HOME`/`${HOME}` reference, expanded to the
  current user's home directory. It's still shown as configured (unexpanded) by `list`/`get`, but
  for switching it must resolve to a clean **absolute** path — an empty, relative, or otherwise
  unresolved `project` fails the switch. Its resolved value is what populates `_PROJECT` (below);
  switching still never `cd`s to it, and it still doesn't need to exist.
- Every other `env-vars` value (shared and project-specific) may reference `$_PROJECT` or
  `${_PROJECT}`, which is substituted with that resolved absolute path. No other variable is
  expanded this way, and this substitution never touches `$(...)`, backticks, or any other shell
  syntax — a value containing those stays exactly as literal as it always has. If you need genuine
  shell expansion or cross-variable composition beyond that, do it in `shell-cmd` (or a
  `shell-functions` body) instead — those run as real shell code.

## `_PROJECT`

`_PROJECT` is a reserved, application-managed variable: env-switcher sets it automatically to the
environment's resolved `project` directory on every switch. Do not declare it yourself under
`env-vars` — settings written before this existed (or that still declare it as a manual
workaround) keep loading, but any declared value is always overwritten by the computed one, never
used. It's available to:

- other `env-vars` values, via `$_PROJECT`/`${_PROJECT}` substitution (see above);
- shared and project-specific `shell-functions`, as an ordinary exported shell variable — quote it
  when using it in a command, e.g. `cd "$_PROJECT"`;
- shared and project-specific `shell-cmd`, the same way.

See [How Switching Works](How-Switching-Works) for the other bundled variables
(`__ENV_SWITCHER_ACTIVE_PROJECT`, `__ENV_SWITCHER_TARGET_SHELL`).

## YAML anchors, aliases, and merge keys

YAML anchors (`&name`), aliases (`*name`), and merge keys (`<<: *name`) are supported — useful when
you want the reuse spelled out explicitly right inside each project (or want more than one reusable
group, unlike the single global `shared:`). An explicit key in the mapping always wins over a
merged one. Two safety limits apply regardless: an anchored value cannot itself reference another
anchor, and the document's total resolved size (after expanding every alias) is capped
independently of the raw file size — see
`specs/001-env-switching/contracts/settings-schema.md` in the repo for the exact rules.

## Shell functions and `shell-cmd`

Shell functions are trusted user-provided executable code. Each is a single body offered to
whichever shell is active — there's no separate `bash`/`zsh` form; a function that must behave
differently per shell branches on something like `$ZSH_VERSION` at runtime. `shell-cmd` is the same
kind of trusted code but anonymous: an unnamed hook that runs as the last step of every switch. If
both `shared` and a project define one, the shared hook runs first, then the project's own —
neither replaces the other.

Bodies are syntax-checked but cannot be made semantically safe. There is no separate confirmation
step before they run — configuring one is itself the trust decision, the same as any other
configured value. Viewing, editing, validating, and reloading never execute them; they only ever
run as part of an actual environment selection.

## Reserved project names

Project names cannot be `help`, `list`, `ls`, `edit`, `get`, `version`, `validate`, `install`,
`rollback`, `uninstall`, `reload`, or `view` — those words are reserved CLI commands, and a project
sharing one of them would be unreachable through `env-switcher <project>`. Use `env-switcher list`
to see configured projects and `env-switcher get <project>` to inspect one, including its resolved
(shared plus project-specific) variables and function bodies.

## Disclosure

`F2`/`view` intentionally displays the complete unmasked file only after a sensitive-data warning.
`F3`/`edit` opens the complete file in `$VISUAL`, then `$EDITOR`. These are the only two
intentional full-file disclosure paths — see [Security Model](Security-Model).

## Worked examples

### Simple

Just projects and plain variables — no `shared:`, no functions, no merging.

```yaml
version: 1

envs:
  dev:
    project: ~/projects/dev
    env-vars:
      APP_ENV: development
      API_URL: http://localhost:3000/api

  staging:
    project: ~/projects/staging
    env-vars:
      APP_ENV: staging
      API_URL: https://staging.example.com/api
```

### More elaborate

`shared:` env-vars, shell-functions, and shell-cmd apply to **every** project automatically — no
merge key required for that. A project overrides a shared name just by defining the same name
itself (`LOG_LEVEL`, `AWS_REGION` for `prod` below); a project's own `shell-cmd` runs after the
shared one, not instead of it.

```yaml
version: 1

shared:
  env-vars:
    LOG_FORMAT: json
    AWS_REGION: eu-west-1
  shell-functions:
    whoami_env: |
      printf 'Project: %s\n' "${PROJECT_NAME:-unknown}"
  shell-cmd: |
    printf 'env-switcher: activated %s\n' "$__ENV_SWITCHER_ACTIVE_PROJECT"

envs:
  dev:
    project: ~/projects/dev
    env-vars:
      PROJECT_NAME: dev
      APP_ENV: development
      AWS_PROFILE: dev-profile
      LOG_LEVEL: debug
    shell-functions:
      deploy: |
        echo "deploying dev..."
    shell-cmd: |
      export DEV_TOOLS_ENABLED=true

  staging:
    project: ~/projects/staging
    env-vars:
      PROJECT_NAME: staging
      APP_ENV: staging
      AWS_PROFILE: staging-profile
      LOG_LEVEL: info

  prod:
    project: ~/projects/prod
    env-vars:
      PROJECT_NAME: prod
      APP_ENV: production
      AWS_PROFILE: prod-profile
      LOG_LEVEL: warn
      # Overrides the shared AWS_REGION for this project only
      AWS_REGION: us-east-1
```

### Simple, with a YAML merge key

```yaml
version: 1

shared:
  env-vars: &common_vars
    LOG_FORMAT: json
    AWS_REGION: eu-west-1

envs:
  dev:
    project: ~/projects/dev
    env-vars:
      <<: *common_vars
      APP_ENV: development
      LOG_LEVEL: debug

  staging:
    project: ~/projects/staging
    env-vars:
      <<: *common_vars
      APP_ENV: staging
      # Overrides the merged AWS_REGION for this project only
      AWS_REGION: us-west-2
```

The shipped starter file (created on first run) is a larger worked example combining all of the
above, plus Unicode values and other edge cases.
