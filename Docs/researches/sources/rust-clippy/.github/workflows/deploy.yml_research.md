# Research: sources/rust-clippy/.github/workflows/deploy.yml

## Purpose
Deploys Clippy documentation to GitHub Pages on master, beta, and `rust-1.*` tag pushes.

## Important APIs/data structures
Sets `TARGET_BRANCH=gh-pages`, `SHA`, and `SSH_REPO`. The deploy job checks out source and gh-pages, sets `TAG_NAME` or `BETA`, fetches deploy helper files from master, generates the lockfile, caches dependencies, runs `cargo collect-metadata`, and calls `.github/deploy.sh`.

## Control flow
The job only runs in `rust-lang/rust-clippy`. It prepares env state based on ref type, builds metadata, starts ssh-agent with `DEPLOY_KEY`, then delegates actual file updates and push to the shell script.

## Dependencies
Depends on GitHub Actions, checkout action, rust-cache, SSH deploy key, Cargo, git, and deploy utility files.

## Integration points
Connects release branches/tags to public documentation updates and version indexes.

## Risks
Secrets are required and deployment is disabled for forks. Pulling deploy files from master can change behavior for beta/tag deployments.

## Test/build signals
Signals are successful metadata collection, no deploy script errors, and a pushed commit or clean no-op on gh-pages.
