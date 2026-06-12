# Research: sources/rust-clippy/.github/deploy.sh

## Purpose
Publishes Clippy documentation assets to the `gh-pages` branch for master, beta, or tagged releases.

## Important APIs/data structures
Uses environment variables `TAG_NAME`, `BETA`, `SHA`, `SSH_REPO`, and `TARGET_BRANCH`. Copies `util/gh-pages` assets, creates tag/stable or beta outputs, runs `util/versions.py`, commits changes, and pushes.

## Control flow
The script rebuilds `out/master`, optionally copies it to a tag directory and updates `stable`, optionally updates `beta`, generates the root version index, then commits only if diffs exist for the relevant deployment mode.

## Dependencies
Depends on Bash, git, Python 3, checked-out `out` gh-pages worktree, util assets, and SSH credentials set by the workflow.

## Integration points
Called by `.github/workflows/deploy.yml` after metadata collection. It maintains the public Clippy documentation website.

## Risks
`rm -rf out/master` and symlink updates are destructive within the gh-pages checkout. Missing env vars or changed gh-pages layout can break deployment.

## Test/build signals
Signals are a clean no-op when no diff exists, a successful deployment commit, and `git push` to the target branch.
