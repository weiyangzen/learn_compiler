# Research: sources/rust/src/tools/clippy/clippy_dev/src/setup/vscode.rs

## Purpose
This setup helper installs or removes VS Code task configuration for Clippy development.

## Important APIs/Data Structures
Public functions are `install_tasks(force_override)` and `remove_tasks`. Constants identify `.vscode`, source file `util/etc/vscode-tasks.json`, and target `.vscode/tasks.json`.

## Control Flow
`install_tasks` checks that `.vscode` is either absent or a directory, creates it when needed, and refuses to overwrite existing tasks unless forced. It then copies the template file. `remove_tasks` deletes the generated task file and attempts to remove `.vscode` only if it becomes empty.

## Dependencies
The implementation uses `std::fs` and `std::path::Path`.

## Integration Points
It is invoked by developer setup/remove commands and relies on the checked-in VS Code task template under `util/etc`.

## Risks
The error message says `task.json` in one path while the actual file is `tasks.json`. If directory creation fails, `check_install_precondition` still returns `true`, so copy will fail later. Force mode deletes existing user task configuration.

## Test/Build Signals
Functional tests should cover creating `.vscode`, refusing existing tasks, forced overwrite, removal, and preserving non-empty `.vscode` directories. Compilation verifies only basic API compatibility.
