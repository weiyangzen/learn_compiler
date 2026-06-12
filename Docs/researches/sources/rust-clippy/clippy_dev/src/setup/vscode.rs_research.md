# Research: sources/rust-clippy/clippy_dev/src/setup/vscode.rs

## Purpose
This file installs or removes VS Code task definitions for common Clippy development workflows.

## Important APIs/data structures
Public APIs are `install_tasks(force_override)` and `remove_tasks`. Constants define `.vscode`, source task file `util/etc/vscode-tasks.json`, and target `.vscode/tasks.json`.

## Control flow
Installation validates or creates `.vscode`, refuses to overwrite an existing task file unless forced, and copies the template. Removal deletes `.vscode/tasks.json` and tries to remove `.vscode` if empty.

## Dependencies
It depends on the checked-in task template and local filesystem state.

## Integration points
`main.rs` exposes setup/remove VS Code task commands. The installed tasks become editor-facing wrappers around repository commands.

## Risks
Force override deletes a user's existing tasks. Directory cleanup is best-effort and silently ignores non-empty or unreadable `.vscode`.

## Test/build signals
Signals are task-file presence and VS Code recognizing the configured tasks.
