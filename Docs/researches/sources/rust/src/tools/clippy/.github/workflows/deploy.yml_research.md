# Research: sources/rust/src/tools/clippy/.github/workflows/deploy.yml

## Purpose

This workflow deploys Clippy documentation to GitHub Pages for master, beta, and release tags. It prepares source and pages checkouts, generates metadata, and invokes `.github/deploy.sh` with SSH credentials.

## Important APIs and Data Structures

The workflow triggers on pushes to `master`, `beta`, and `rust-1.**` tags. It sets `TARGET_BRANCH`, `SHA`, and `SSH_REPO`, derives `TAG_NAME` or `BETA`, checks out `gh-pages` to `out`, caches Rust dependencies, runs `cargo collect-metadata`, and uses `secrets.DEPLOY_KEY`.

## Control Flow

On the official `rust-lang/rust-clippy` repository, the job checks out source and pages, computes release/beta environment flags, refreshes deploy helper files from master, generates a lockfile, restores cache, collects metadata, starts ssh-agent, adds the deploy key, and runs the deploy script.

## Dependencies

It depends on GitHub Actions, checkout v6, rust-cache, rustup/Cargo, git, ssh-agent, a valid deploy key secret, and the deploy script plus utility files.

## Integration Points

The workflow integrates with Clippy's documentation publishing pipeline and the pages branch layout expected by `.github/deploy.sh` and `util/versions.py`.

## Risks

Deployment is gated to the upstream repository, but secret handling and SSH push permissions remain sensitive. Fetching deploy files from master during beta/tag builds avoids stale deploy logic but couples releases to master branch availability.

## Test and Build Signals

Signals include successful official-repo deploy runs, generated metadata, committed pages changes when docs differ, no-op exits when unchanged, and updated GitHub Pages content for master, beta, stable, and tags.
