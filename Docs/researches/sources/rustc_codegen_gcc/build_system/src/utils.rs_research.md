# Research: sources/rustc_codegen_gcc/build_system/src/utils.rs

## Purpose
This module provides shared build-system utilities for process execution, command error reporting, cargo installation checks, rustc/toolchain introspection, git cloning, filesystem operations, directory walking, argument splitting, symlink creation, and sysroot path calculation.

## Important APIs/Data Structures
Command helpers include `run_command`, `run_command_with_env`, `run_command_with_output`, `run_command_with_output_and_env`, and `get_command_inner`. `RustcVersionInfo` stores parsed `rustc -vV` fields. `CloneResult` records clone status, repo name, and directory. Filesystem helpers include `create_dir`, `remove_file`, `create_symlink`, `walk_dir`, and `get_sysroot_dir`. `split_args` parses simple whitespace-separated flag strings with quote-awareness.

## Control Flow
Execution helpers create `Command` values, optionally set cwd/env, capture output or stream status, and route failures through `check_exit_status`. `cargo_install` checks `cargo install --list` before attempting installation and treats install failure as non-fatal. Toolchain helpers parse `rust-toolchain` and `rustc -vV`. Git clone helpers derive repository names from URLs and skip cloning when the destination directory already exists.

## Dependencies
The module uses standard process/filesystem APIs and Unix-only signal inspection when available. It expects external commands such as `cargo`, `git`, `uname`, `rustc`, and `rustup` depending on caller paths.

## Integration Points
Nearly every build-system command uses these helpers. `ConfigInfo` depends on OS/rustc/symlink/command helpers; `prepare` and `test` use clone, walk, and command helpers; `fmt` uses traversal and command execution.

## Risks
Error messages convert `OsStr` arguments with `to_str().unwrap()`, so non-UTF-8 paths can panic. `split_args` preserves quotes in returned arguments and is not a full shell parser. `cargo_install` suppresses install failures, so later commands may fail farther from the cause. `walk_dir` recursion behavior is caller-controlled and does not sort entries.

## Test/Build Signals
The included unit test covers selected `split_args` quote and whitespace behavior. Broader validation comes indirectly through every build-system command's command execution, clone behavior, and rustc version parsing.
