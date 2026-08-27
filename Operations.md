# Operations

## Cutting a release

Run the `Release` workflow from the Actions tab (`workflow_dispatch`, no tag push needed) and pick
a version-bump type (`patch` — default, `minor`, or `major`). It computes the next `vX.Y.Z` from
the latest existing tag, runs the test suite, creates and pushes that tag, cross-builds
`linux/amd64`, `linux/arm64`, `darwin/amd64`, and `darwin/arm64`, zips each binary, and publishes a
GitHub Release with the zips plus `SHA256SUMS`. `CI` (`.github/workflows/ci.yml`) runs the same
checks natively on Linux, Intel macOS, and Apple Silicon macOS on every push/PR.

## Verify a release

Download the platform `.zip` together with `SHA256SUMS`, verify, then unzip:

```bash
sha256sum --check SHA256SUMS      # Linux
shasum -a 256 --check SHA256SUMS  # macOS
unzip env-switcher_<os>_<arch>.zip
```

Only use the checksum entry matching `linux|darwin` and `amd64|arm64`. Release artifacts are
self-contained and do not require root privileges.

## Install

Running the bare binary (`env-switcher`, no arguments) from anywhere — a fresh download, a build
in `dist/`, wherever — self-installs: on a machine with nothing at
`~/.env-switcher/bin/env-switcher` yet, it asks once before creating `~/.env-switcher`, writing the
starter settings file, copying itself to `~/.env-switcher/bin/`, and adding the managed shell
function; on a machine that already has that executable, it silently refreshes both without
asking. Declining the first-run prompt, or running with any other supported shell, leaves the
environment untouched beyond what was requested.

The explicit form is still available and useful for a specific shell/profile override, or a
non-interactive install:

```bash
env-switcher install --shell zsh
# or
env-switcher install --shell bash
```

Installation copies the executable to `~/.env-switcher/bin/env-switcher` and atomically reconciles
one managed `env-switcher` shell function — plus its project-name tab-completion — in `.zshrc` or
`.bashrc`. A fresh install inserts the block 5 lines before the end of the profile rather than
strictly appending at the end, so a user's own trailing lines (a prompt theme, another tool's
`eval "$(... init)"`) keep running after it; reconciling an existing block never moves it. Existing
profiles are backed up under `~/.env-switcher/backups/`. Symlink profiles and malformed markers
fail closed. Running `install` again after upgrading the binary re-syncs the managed block to the
latest wrapper. If an executable from before the `bin/` convention existed
(`~/.env-switcher/env-switcher`), it's removed once the canonical `bin/env-switcher` copy is
confirmed in place — never before, and never if it's a symlink or owned by a different user.

Tab-completion (`env-switcher <TAB>`) reads project names from `settings.yaml` via `yq`, falling
back to `env-switcher list` itself if `yq` isn't installed (only once `settings.yaml` already
exists, so completion can never create one); either way it degrades to no candidates and no error
if nothing is available, and never touches `current-env` or runs anything configured. See
[Shell Completion](Shell-Completion) for the full picture.

## Upgrade

```bash
env-switcher upgrade          # or: env-switcher --upgrade
env-switcher upgrade --yes    # skip the confirmation, e.g. for scripted use
```

First checks and reports, on stderr, before touching anything:

```text
→ checking https://github.com/oleksdovz/env-switcher for the latest release
  current version   v1.0.0
  latest release    v1.2.0
  platform          darwin/arm64

Upgrade v1.0.0 -> v1.2.0? [y/N]
```

The version comparison is **semantic**, against the latest **stable** (non-draft, non-prerelease)
release of [oleksdovz/env-switcher](https://github.com/oleksdovz/env-switcher) — not just "most
recently published" — and reports `✓ already up to date (<version>)` and stops right there if
nothing newer is available. A locally built binary (an unreleased "dev" version, which isn't a
release to compare against) is always treated as behind, so it can still upgrade. Declining the
prompt (or an unrecognized argument) exits without changing anything.

Confirmed, it narrates each step on stderr as it happens (`→ downloading ...`, `→ verifying
checksum`, `→ extracting env-switcher`, `→ installing ...`), then:

1. picks the release asset matching the running `GOOS`/`GOARCH` (failing with an actionable
   message, listing what the release *does* publish, if there's no build for your platform);
2. downloads it to a temporary file in `~/.env-switcher/bin/`;
3. verifies it against the release's published `SHA256SUMS` — a release with no checksum file is
   treated as a hard failure, never installed unverified;
4. if the asset is an archive, extracts only the single expected `env-switcher` executable,
   rejecting absolute paths, `..` traversal, symlinks, or any other archive entry;
5. atomically replaces `~/.env-switcher/bin/env-switcher`, then prints (on stdout) the old
   version, new version, and installed path.

The existing binary is left untouched if any of these steps fails. `F6` in the interactive picker
(with its own confirmation dialog) drives the identical underlying check-then-install call — see
`internal/upgrade` and `internal/app/upgrade.go` in the repo — it's never reimplemented in the TUI;
only the CLI narrates it step by step, since the TUI has its own status line.

## Rollback and uninstall

```bash
env-switcher rollback --shell zsh
env-switcher uninstall --shell zsh
```

Rollback verifies the latest matching backup digest before restoration. Uninstall removes only the
managed block and installed executable; settings and backups remain.

Validate with `env-switcher validate`. If installation fails after copying the executable, the
unchanged profile will not invoke it; rerun installation or use rollback after correcting the
reported filesystem condition.

## Switching

`env-switcher <project>` (bare or via `--select`) and the TUI both resolve the effective
environment and write it to `~/.env-switcher/current-env` (`0600`) — the only three actions that
ever do. The installed shell function clears that file *before* every invocation and `source`s it
afterward only if the invocation just rewrote it, so any other command (`--help`, `list`, `get`,
`version`, `validate`, `reload`, `view`, `edit`, `install`, `upgrade`, `rollback`, `uninstall`) —
and a failed switch attempt — never reactivates whatever an earlier, unrelated successful switch
left behind. See [Security Model](Security-Model) for the failure-handling contract.

---

> `settings.yaml` and `current-env` are plaintext and not a secure secret store. Use short-lived
> credentials and a dedicated secret manager for sensitive environments.
