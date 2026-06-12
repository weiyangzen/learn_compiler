# Research: sources/rust/compiler/rustc_codegen_gcc/build_system/src/utils.rs

## Purpose

`utils.rs` provides shared build-system helpers for process execution, rustc/toolchain version discovery, Cargo tool installation, git cloning, filesystem operations, directory traversal, argument splitting, and symlink creation.

## Important APIs and Data Structures

- Command helpers: `run_command`, `run_command_with_env`, `run_command_with_output`, `run_command_with_output_and_env`, and `get_command_inner`.
- Version helpers: `RustcVersionInfo`, `rustc_toolchain_version_info`, `rustc_version_info`, and `get_toolchain`.
- Repository helpers: `CloneResult`, `git_clone`, and `git_clone_root_dir`.
- Filesystem helpers: `create_dir`, `walk_dir`, `remove_file`, `create_symlink`, and `get_sysroot_dir`.
- `split_args()` tokenizes space-separated flag strings while respecting quotes and escapes.

## Control Flow

Command wrappers construct `std::process::Command`, optionally set cwd and env, execute or spawn/wait, then convert non-success statuses and captured output into `String` errors. Version helpers run `rustc -vV` and parse colon-delimited metadata. Git clone helpers derive repository names from URLs and skip cloning when the destination already exists. `walk_dir()` applies callbacks to each entry and optionally recurses.

## Dependencies

The module depends on standard collections, filesystem, process, path, and OS-specific process status APIs. External command dependencies include rustc, rustup, cargo, git, uname, and any command passed by callers.

## Integration Points

Nearly every build-system module depends on these helpers. Config setup, preparation, testing, clone-gcc, rust tools, and fuzzing all share the same command error formatting and filesystem primitives.

## Risks

Error formatting assumes command arguments are valid UTF-8. `cargo_install()` intentionally ignores installation failure, which keeps setup permissive but can hide missing optional tools. `split_args()` preserves quote characters in tokens rather than shell-unquoting them, so callers must expect that behavior. `walk_dir()` has no deterministic sorting, so callers that require order must sort their collected paths.

## Test and Build Signals

The included unit test covers missing quotes, quoted tokens, and trailing whitespace in `split_args()`. Broader signals are clear command error messages with stdout/stderr, correct rustc version parsing, idempotent git clone skipping, and successful directory traversal by prepare/test workflows.
