# Research: sources/rust/library/std/src/sys/paths/hermit.rs

## Purpose

This file implements the small subset of environment path functions available on Hermit. It supplies fixed current directory and temporary directory values.

## Important APIs/Data Structures

The public functions are `getcwd` and `temp_dir`.

## Control Flow

`getcwd` returns `/` without querying an OS service. `temp_dir` returns `/tmp`.

## Dependencies

The file depends on `io::Result` and `PathBuf`.

## Integration Points

`sys/paths/mod.rs` selects this module for `target_os = "hermit"` and combines it with unsupported stubs for path-list joining, splitting, `chdir`, `current_exe`, and `home_dir`.

## Risks

The fixed paths may not reflect future Hermit filesystem behavior. Callers cannot infer that `chdir` or executable lookup is supported just because `getcwd` returns a path.

## Test/Build Signals

Build signals are Hermit target compilation. Tests should confirm returned defaults and that unsupported functions come from the companion unsupported module.
