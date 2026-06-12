# Research: sources/rust/src/tools/clippy/clippy_dev/src/setup/git_hook.rs

## Purpose
This setup helper installs or removes Clippy's pre-commit Git hook in a normal Clippy clone.

## Important APIs/Data Structures
Public functions are `install_hook(force_override)` and `remove_hook`. Constants define the expected repository `.git` directory, source hook script `util/etc/pre-commit.sh`, and target hook path `.git/hooks/pre-commit`.

## Control Flow
`install_hook` calls `check_precondition`, which verifies `.git` exists and avoids overwriting an existing hook unless `force_override` is set. Installation copies the checked-in hook script to the Git hooks directory. `remove_hook` deletes the target hook if present. `delete_git_hook_file` centralizes deletion and error reporting.

## Dependencies
The file uses `std::fs` and `std::path::Path`.

## Integration Points
It is exposed through `cargo dev setup/remove git-hook` style commands. The hook itself references Clippy developer formatting tooling, so the implementation intentionally avoids installing from inside the Rust monorepo layout.

## Risks
It only supports repositories where `.git` is a directory, not worktrees or layouts where `.git` is a file. Existing hooks are protected unless force is specified, but force deletes them. Copy failures are reported rather than retried.

## Test/Build Signals
Build validation is straightforward. Functional tests should use temporary repository-like directories to verify precondition failures, force overwrite, permission-preserving copy behavior, and removal paths.
