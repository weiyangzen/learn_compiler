# Research: sources/rust-clippy/clippy_dev/src/setup/git_hook.rs

## Purpose
This file installs or removes Clippy's pre-commit hook from a normal Clippy checkout.

## Important APIs/data structures
Public APIs are `install_hook(force_override)` and `remove_hook`. Constants define `.git`, the source hook `util/etc/pre-commit.sh`, and target `.git/hooks/pre-commit`.

## Control flow
Installation checks that `.git` exists and that the target hook is absent or force-removable, then copies the checked-in hook script. Removal deletes the target hook if present. `delete_git_hook_file` centralizes deletion and error reporting.

## Dependencies
It depends on a standard `.git` directory and the checked-in hook script having executable permissions preserved by Git.

## Integration points
`main.rs` dispatches setup and remove git-hook commands here. The hook itself references `cargo dev fmt` behavior outside this file.

## Risks
It deliberately avoids `git rev-parse`, so worktrees or rust-tree embeddings may not be supported. Force override deletes any existing pre-commit hook.

## Test/build signals
Signals are the presence or absence of `.git/hooks/pre-commit` and successful pre-commit execution on later commits.
