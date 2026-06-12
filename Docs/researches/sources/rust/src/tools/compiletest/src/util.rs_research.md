# Research: sources/rust/src/tools/compiletest/src/util.rs

## Purpose
This file provides shared utility functions and macros for compiletest. It handles dynamic-library search path environment variables, path extension manipulation, recursive directory copying, lazily compiled regexes, and string-backed enum generation.

## Important APIs/Data Structures
- `make_new_path`, `lib_path_env_var`, and `dylib_env_var` model platform-specific library search path variables.
- `Utf8PathBufExt::with_extra_extension` appends an extension without replacing an existing one.
- `add_dylib_path` prepends paths to the command's dynamic-library lookup environment.
- `copy_dir_all` recursively copies a directory tree.
- `static_regex!` creates a per-call-site `OnceLock<Regex>`.
- `string_enum!` generates enum variants, `VARIANTS`, `STR_VARIANTS`, `to_str`, `Display`, and `FromStr`.

## Control Flow
Path helpers choose platform-specific environment variable names and separators. `add_dylib_path` reads the current process environment, chains new paths before old paths, and writes the joined result into a `Command`. `copy_dir_all` creates the destination, iterates source entries, recurses into directories, and copies files. The macros expand at compile time into small reusable helper implementations.

## Dependencies
The module depends on `std::env`, `std::process::Command`, `camino`, `regex`, and `std::sync::OnceLock` via macro expansion.

## Integration Points
`runtest.rs` uses these helpers for executable naming, dynamic-library path setup, normalization regexes, and mode enum parsing. `run_make.rs` uses `copy_dir_all` and `dylib_env_var`. Many modules use `static_regex!`.

## Risks
- `make_new_path` asserts Windows, so accidental non-Windows calls panic.
- `add_dylib_path` overwrites any prior environment setting on the `Command`, as documented.
- `copy_dir_all` assumes UTF-8 paths and copies files without preserving all metadata.
- `static_regex!` unwraps regex compilation, so invalid literals panic at runtime on first use.

## Test/Build Signals
`util/tests.rs` validates `with_extra_extension`. Broader signals come from compiletest subprocesses finding the right dynamic libraries and from regex-backed normalization paths working across test suites.
