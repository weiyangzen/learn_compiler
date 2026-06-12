# Research: sources/rust/library/std/tests/env.rs

## Purpose
This file tests read-only and formatting aspects of `std::env`, including executable path lookup, current directory access, PATH splitting/joining, and debug output of environment iterators.

## Important APIs/Data Structures
The tests exercise `current_exe`, `current_dir`, `split_paths`, `join_paths`, `args`, `args_os`, `vars`, and `vars_os`. Platform-specific expected values use `PathBuf` and `OsStr`.

## Control Flow
Each test is independent. Platform-specific `split_paths_*` helpers parse strings into `PathBuf` lists and compare them to expected paths. `join_paths_*` helpers build path-list strings and check invalid separator handling. The debug tests compare iterator `Debug` output to formatting of collected vectors.

## Dependencies
The file depends on `std::env::*`, `std::path::Path`, and the local `common` module declaration, although this file does not call common helpers. It has cfg-specific tests for Windows, Unix, and UEFI.

## Integration Points
The tests integrate with platform path-list parsing rules, executable discovery, and the `Debug` implementations for std environment iterator wrapper types.

## Risks
PATH syntax differs by target. Windows quoting and semicolon behavior, Unix colon behavior, and UEFI separators are all easy to regress. `current_exe` and `current_dir` depend on platform support and are ignored for Emscripten, WASI, and SGX where appropriate.

## Test/Build Signals
Passing assertions confirm expected platform parsing and debug formatting. Target cfg attributes are the key build signal because only the relevant platform sections compile and run.
