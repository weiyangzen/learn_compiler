# Research: sources/rust/src/ci/scripts/verify-backported-commits.sh

## Purpose
This script enforces that beta and stable branch commits correspond to upstream commits or explicitly declare that they backport nothing.

## Important APIs/Data Structures
Important constants are `BETA_LIMIT` and `STABLE_LIMIT`. Functions are `verify_backported_commits_main`, `verify_cherries`, `get_backport`, and `is_in_default_branch`.

## Control Flow
It runs only when the CI base branch is beta or stable. For beta, it verifies HEAD commits against main; for stable, it verifies against main and beta. It uses `git cherry`, parses commit messages for `backport-of: <sha>` or `backport-of: nothing`, and reports missing or invalid markers.

## Dependencies
It depends on Git history, remote refs such as `origin/HEAD` and `origin/beta`, commit message conventions, and shared CI branch helpers.

## Integration Points
Release branch PR workflows use it to prevent accidental branch-only changes without provenance.

## Risks
Shallow or missing refs can make ancestry checks unreliable. Regex matching only captures lowercase hex SHAs or `nothing`.

## Test/Build Signals
Signals are printed checkmarks for valid backports and nonzero exit with grouped commit lists for missing or bad backport metadata.
