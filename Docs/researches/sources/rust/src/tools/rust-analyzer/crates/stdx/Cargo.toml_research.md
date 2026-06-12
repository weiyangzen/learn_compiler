# Research: sources/rust/src/tools/rust-analyzer/crates/stdx/Cargo.toml

## Purpose
This manifest defines the `stdx` crate, rust-analyzer's shared standard-library extension crate. It gathers small utilities, macros, process helpers, threading wrappers, and optional backtrace support.

## Important APIs and Data Structures
The library disables doctests. Features are optional `backtrace` and `force-always-assert`. Dependencies include `jod-thread`, `crossbeam-channel`, `crossbeam-utils`, `itertools`, `tracing`, and platform-specific process/QoS dependencies.

## Control Flow
Cargo selects Unix dependencies for `libc`, Windows dependencies for `miow` and `windows-sys`, and optional `backtrace` only when enabled. The manifest warns maintainers to think carefully before adding dependencies.

## Dependencies
Workspace dependencies include `crossbeam-channel`, `itertools`, `tracing`, and `libc`. Direct crates include `jod-thread`, `crossbeam-utils`, optional `backtrace`, `miow`, and `windows-sys`.

## Integration Points
Many rust-analyzer crates use `stdx` for lightweight shared helpers. The `force-always-assert` feature affects recoverable assertion macros globally.

## Risks
Adding dependencies here increases the entire rust-analyzer dependency graph. Platform dependency changes can break process streaming or thread QoS behavior on Unix/Windows.

## Test/Build Signals
`cargo test -p stdx` exercises unit tests in utility modules. Platform-specific build jobs are needed for Unix, Windows, and wasm process branches.
