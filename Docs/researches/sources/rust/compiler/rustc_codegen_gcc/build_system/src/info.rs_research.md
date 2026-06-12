# Research: sources/rust/compiler/rustc_codegen_gcc/build_system/src/info.rs

## Purpose

`info.rs` implements the build-system `info` subcommand. Its current behavior is to resolve and print the libgccjit/GCC path that the configuration would use, without downloading GCC.

## Important APIs and Data Structures

- `run()` is the only exported entry point.
- `ConfigInfo::default()`, `parse_argument()`, and `setup_gcc_path()` provide configuration parsing and path resolution.
- `config.no_download = true` prevents the informational command from triggering a GCC download.

## Control Flow

`run()` skips the executable name and `info` command, parses remaining options through `ConfigInfo`, handles `--help`, disables downloads, resolves the GCC path, and prints it when present.

## Dependencies

The file depends on `crate::config::ConfigInfo` and on command-line arguments from `std::env::args()`. The accepted non-help options are whatever `ConfigInfo::parse_argument` recognizes.

## Integration Points

The root dispatcher in `build_system/src/main.rs` routes `info` to this module. It is useful for scripts and users that need the selected libgccjit location before running build, test, or rustc wrapper commands.

## Risks

The help text says "Display the path where the libgccjit will be located", but parsing still accepts broader configuration flags. If `setup_gcc_path()` has side effects beyond path discovery, this command inherits them except for downloads. It prints nothing when no `gcc_path` is resolved, which may be ambiguous to callers.

## Test and Build Signals

Signals include `build_system info --help` returning successfully, `build_system info` printing the configured GCC path, and paths changing as expected when config arguments select a system or custom GCC location.
