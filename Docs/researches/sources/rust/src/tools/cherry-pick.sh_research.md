# Research: sources/rust/src/tools/cherry-pick.sh

## Purpose

`cherry-pick.sh` automates backport cherry-picks while preserving a trace to the original commit. It cherry-picks each requested revision and amends the resulting commit message with a `(backport-of: <sha>)` note.

## Important APIs and Data Structures

The script defines `print_error`, `full_sha`, `commit_message_with_backport_note`, and `cherry_pick_commit`. State is shell-local and commit identities are resolved through `git rev-parse`.

## Control Flow

For each command-line argument, the script resolves a full object SHA, runs `git cherry-pick`, and immediately amends the commit message using the original commit body with a backport note inserted after the first line.

## Dependencies

It depends on Bash, strict shell options, process substitution, `git rev-parse`, `git log`, `git cherry-pick`, `git commit --amend`, and `awk`.

## Integration Points

The script is release/backport workflow tooling for Rust repository branches. The generated backport note can be consumed by humans or automation that tracks which upstream commit a backport came from.

## Risks

Merge conflicts, invalid commit names, or non-commit objects interrupt the script. `echo $message` performs shell word splitting on the message content, so unusual commit bodies may lose formatting before `awk` rewrites them.

## Test and Build Signals

Signals include successful cherry-pick and amend for a valid commit, clear failure for invalid revisions, and final commit messages containing the original subject plus the correct `backport-of` SHA.
