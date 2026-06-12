# Research: sources/rust/src/tools/miri/.github/workflows/sysroots.yml

## Purpose
This scheduled GitHub Actions workflow builds Miri sysroots for tier 2 targets and notifies maintainers when scheduled sysroot builds fail.

## Important APIs/data structures
The workflow triggers daily at 04:44 UTC. Jobs are `sysroots` and `sysroots-cron-fail-notify`. Artifacts are named `failures` and expected at `failures.tar.gz`.

## Control flow
The `sysroots` job checks out the repo, installs nightly and `rustup-toolchain-install-master`, installs a Miri toolchain with rust-docs, installs Miri, installs BeautifulSoup, runs `./ci/build-all-targets.sh`, and always uploads failure artifacts. The notification job downloads artifacts on failure or cancellation, unpacks them, lists failed targets, and sends a Zulip message.

## Dependencies
It depends on GitHub Actions, `actions/checkout`, `actions/upload-artifact`, `actions/download-artifact`, Rustup, Cargo, Python/pip, BeautifulSoup, and Zulip credentials.

## Integration points
The workflow exercises Miri's sysroot build scripts independently from the main CI workflow and reports failures to the `miri` Zulip stream.

## Risks
The notification job assumes `failures.tar.gz` exists after failed builds. Secrets must be configured. Artifact action version changes can affect upload/download semantics.

## Test/build signals
Successful sysroot builds complete the `sysroots` job. Failure signals include uploaded `failures.tar.gz` and a Zulip notification listing failed targets.
