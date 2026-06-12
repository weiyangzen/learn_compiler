# Research: sources/rust/src/bootstrap/src/utils/shared_helpers.rs

## Purpose
`shared_helpers.rs` provides small helper functions that are used both by bootstrap and by bootstrap shim binaries. It deliberately avoids dependencies on other bootstrap modules to keep shim binaries small and easy to compile.

## Important APIs and Data Structures
The module exposes `dylib_path_var`, `dylib_path`, `exe`, `parse_rustc_verbose`, `parse_rustc_stage`, `maybe_dump`, and `parse_value_from_args`. It has no custom structs or enums.

## Control Flow
`dylib_path_var` selects the dynamic library path environment variable for the current platform. `dylib_path` parses that variable with `env::split_paths`. `exe` appends target-specific executable extensions such as `.exe`, `.efi`, or `.wasm`. `parse_rustc_verbose` parses `RUSTC_VERBOSE` or returns zero. `parse_rustc_stage` parses `RUSTC_STAGE` or prints shim-specific diagnostics and exits with code 101.

`maybe_dump` checks `DUMP_BOOTSTRAP_SHIMS`, appends a debug rendering of a command to a named dump file, and replaces `BUILD_OUT` and `CARGO_HOME` values with placeholders. `parse_value_from_args` scans an `OsString` argument list for either `key=value` or `key value` forms.

## Dependencies
Only standard library modules are used: environment variables, filesystem append options, I/O writing, process `Command`, string parsing, and `OsString`.

## Integration Points
`helpers.rs` re-exports `dylib_path` and `dylib_path_var` and wraps `exe` for `TargetSelection`. Rustc/rustdoc shims include this file by path and use the environment parsers and dump support. `prepare_behaviour_dump_dir` in `lib.rs` prepares the dump directory consumed by `maybe_dump`.

## Risks
`maybe_dump` unwraps `BUILD_OUT` and `CARGO_HOME` when dumping is enabled, so those variables must be set together with `DUMP_BOOTSTRAP_SHIMS`. `parse_value_from_args` unwraps argument UTF-8 conversion. `parse_rustc_stage` exits the process rather than returning an error. Platform detection in `exe` and `dylib_path_var` must stay aligned with target behavior.

## Test and Build Signals
The file notes that tests live under a separate shared-helper test module rather than a local `tests` submodule, because shims include this file directly. Build signals include shim startup diagnostics, generated dump files, parsed wrapper environment values, and correct target-specific executable names.
