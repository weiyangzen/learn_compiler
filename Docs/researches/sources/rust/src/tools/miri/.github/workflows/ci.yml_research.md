# Research: sources/rust/src/tools/miri/.github/workflows/ci.yml

## Purpose
This GitHub Actions workflow defines Miri CI, scheduled rustc synchronization, coverage, bootstrap checks, and scheduled failure notifications.

## Important APIs/data structures
Triggers are `merge_group`, pull requests to `master`, and a daily cron at 04:44 UTC. Jobs include `test`, `style`, `bootstrap`, `coverage`, `conclusion`, `cron-rustc-pull`, and `cron-fail-notify`. The `test` job uses a host-target matrix across Linux, macOS, Windows, and ARM variants.

## Control flow
Matrix jobs checkout, optionally install multiarch/qemu/cross GCC, run the local setup action, test Miri, and run clippy. Style checks run fmt, clippy variants, and rustdoc. Bootstrap clones rust-lang/rust at `rust-version`, symlinks Miri into `src/tools/miri`, and runs `./x check miri`. Scheduled jobs pull rustc changes with `rustc-josh-sync`, create PRs, and notify Zulip on failures.

## Dependencies
It depends on GitHub-hosted runners, actions `checkout`, `cache`, `create-github-app-token`, and external tools including `rustup-toolchain-install-master`, `josh-sync`, `gh`, `zulip`, Python/pip, qemu, and cross GCC packages.

## Integration points
The workflow integrates the standalone Miri repository with rust-lang/rust through `rustc-josh-sync` and bootstrap symlinking. The `conclusion` job is the merge-queue summary gate.

## Risks
The `needs` arrays must stay synchronized with required jobs. Scheduled PR creation relies on secrets/vars and GitHub app tokens. Ubuntu mirror reliability is explicitly noted for disabled architectures.

## Test/build signals
Signals are GitHub Actions job statuses. The conclusion job uses `jq` to require all dependency results be `success`; cron failure notification posts Zulip messages when scheduled dependencies fail.
