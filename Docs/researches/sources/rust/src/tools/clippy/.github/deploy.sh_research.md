# Research: sources/rust/src/tools/clippy/.github/deploy.sh

## Purpose

`deploy.sh` publishes Clippy documentation to the `gh-pages` branch. It refreshes the master docs, optionally snapshots tagged releases, updates stable/beta pointers, regenerates the version index, commits changes, and pushes.

## Important APIs and Data Structures

The script relies on environment variables `TAG_NAME`, `BETA`, `SHA`, `SSH_REPO`, and `TARGET_BRANCH`. It manipulates the `out` checkout, copies assets from `util/gh-pages`, runs `util/versions.py`, and uses git commands for status, diff, add, commit, and push.

## Control Flow

The script removes `out/master`, rebuilds it from static assets, handles tag or beta-specific copies, regenerates the root version index, configures git identity, checks whether relevant outputs changed, commits the correct paths, and pushes to the target branch.

## Dependencies

It depends on Bash, `cp`, `rm`, `ln`, Python 3, git, and a prepared `out` directory that is already a checkout of the pages branch. It is normally run from the deploy GitHub Actions workflow.

## Integration Points

`deploy.yml` sets up both repository checkouts, metadata generation, SSH credentials, and environment variables before invoking this script. The generated pages serve Clippy lint documentation and version indexes.

## Risks

The script uses `set -ex`, so missing environment variables or commands fail loudly. Symlink handling for `stable`, beta copying, and change detection must match the pages branch layout. Running it outside the workflow can push unintended documentation changes.

## Test and Build Signals

Signals include successful deploy workflow runs, no-op exits when generated docs are unchanged, correct `out/master`, `out/beta`, tag directories, `stable` symlink, updated `index.html`, and successful push to `gh-pages`.
