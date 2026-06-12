# Research: sources/rust/src/ci/publish_toolstate.sh

## Purpose
This script publishes current Rust toolstate data to the external toolstate repository at the end of auto builds.

## Important APIs/Data Structures
It sets `MESSAGE_FILE`, configures Git identity and credential storage, clones `$TOOLSTATE_REPO`, records the current checkout commit and subject, and calls `src/tools/publish_toolstate.py`.

## Control Flow
After cloning the toolstate repo, it retries up to five times: generate/update toolstate files, attempt a commit using the generated message, push to `master`, or on push failure sleep briefly, fetch/reset to `origin/master`, and retry.

## Dependencies
It depends on `shared.sh` for `ciCheckoutPath`, Git, `TOOLSTATE_REPO_ACCESS_TOKEN`, `$TOOLSTATE_REPO`, and the Python publishing tool in the Rust checkout.

## Integration Points
`jobs.yml` enables `TOOLSTATE_PUBLISH` in production environments and selected jobs upload per-platform toolstate JSON. This script updates the repository-level current status.

## Risks
Concurrent auto builds can race on the toolstate repo, hence retry/reset logic. Credentials are written to `$HOME/.git-credentials` in CI.

## Test/Build Signals
Signals are successful commit/push to the toolstate repo or a clean no-op when there is nothing to commit.
