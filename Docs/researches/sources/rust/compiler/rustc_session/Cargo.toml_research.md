# Research: sources/rust/compiler/rustc_session/Cargo.toml

## Purpose
This manifest defines the `rustc_session` compiler crate, its Rust edition, and its direct dependencies. The crate hosts session configuration, diagnostics, lint/session state, and interfaces shared by many compiler phases.

## Important APIs/Data Structures
The manifest declares package name `rustc_session`, version `0.0.0`, and edition `2024`. Its dependency list includes command-line parsing (`getopts`), compiler infrastructure crates such as `rustc_errors`, `rustc_feature`, `rustc_span`, `rustc_target`, `rustc_data_structures`, and serialization support through `rustc_serialize`.

## Control Flow
There is no runtime control flow. Cargo uses the manifest to resolve local path dependencies and platform-specific dependencies.

## Dependencies
General dependencies are kept tidy-alphabetical and point mostly to sibling compiler crates. Unix builds add `libc`. Windows builds add the `windows` crate with `Win32_Foundation` and `Win32_System_LibraryLoader` features.

## Integration Points
The manifest is the build-system entry point for all source files under `rustc_session/src`. `config.rs` depends on `getopts`, target/spec crates, diagnostics, and span types declared here. `cstore.rs`, `errors.rs`, and `code_stats.rs` similarly rely on the listed compiler crates.

## Risks
Changing dependency ordering may violate tidy expectations. Removing path dependencies can break source modules even when a dependency seems only indirectly used. Platform-specific dependency changes can affect Unix signal handling or Windows dynamic-library/session functionality outside the files in this work item.

## Test/Build Signals
The primary signal is successful Cargo/bootstrap compilation of `rustc_session` on supported targets. Tidy checks likely enforce dependency ordering between `tidy-alphabetical-start` and `tidy-alphabetical-end`.
