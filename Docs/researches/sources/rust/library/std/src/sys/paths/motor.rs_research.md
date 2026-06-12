# Research: sources/rust/library/std/src/sys/paths/motor.rs

## Purpose

This file implements Motor OS path environment operations backed by `moto_rt`. It provides current directory, directory changes, executable path, and temporary directory.

## Important APIs/Data Structures

The public functions are `getcwd`, `chdir`, `current_exe`, and `temp_dir`.

## Control Flow

`getcwd`, `chdir`, and `current_exe` delegate to `moto_rt` filesystem or process APIs and convert errors with `map_motor_error`. `temp_dir` returns `moto_rt::fs::TEMP_DIR`.

## Dependencies

The file depends on Motor OS string extensions, `moto_rt::fs`, `moto_rt::process`, `PathBuf`, and `map_motor_error`.

## Integration Points

`sys/paths/mod.rs` selects this module for `target_os = "motor"` and pairs it with unsupported path-list and home-dir support.

## Risks

Path conversion uses `OsStrExt::as_str`, so Motor path strings must be valid in that platform encoding. Path-list APIs remain unsupported, which may affect `PATH` behavior and process lookup.

## Test/Build Signals

Build signals are Motor target compilation with `moto_rt`. Tests should cover current directory round trips, `chdir` error mapping, executable path lookup, and temp directory constant behavior.
