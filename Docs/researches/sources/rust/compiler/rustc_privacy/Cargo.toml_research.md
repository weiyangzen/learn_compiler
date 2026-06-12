# Research: sources/rust/compiler/rustc_privacy/Cargo.toml

## Purpose

This manifest declares the `rustc_privacy` compiler crate. It records package metadata and the internal compiler crates required for privacy checking, diagnostics, type reasoning, HIR traversal, session state, spans, and tracing.

## Important APIs/Data Structures

- Package name: `rustc_privacy`.
- Version: `0.0.0`.
- Edition: `2024`.
- Dependencies include `rustc_ast`, `rustc_data_structures`, `rustc_errors`, `rustc_hir`, `rustc_macros`, `rustc_middle`, `rustc_session`, `rustc_span`, `rustc_ty_utils`, and `tracing`.
- The dependency list is bracketed by tidy alphabetical comments.

## Control Flow

As a Cargo manifest, this file has no runtime control flow. Cargo/rustbuild reads it to compile the crate and resolve local compiler-crate paths plus the external `tracing` dependency.

## Dependencies

All compiler dependencies are local path dependencies under `../`. `tracing = "0.1"` is an external crate dependency used for instrumentation.

## Integration Points

This manifest integrates `rustc_privacy` into the compiler workspace/build graph. The `rustc_macros` dependency enables diagnostic derives in `src/errors.rs`; `rustc_errors` and `rustc_span` supply diagnostic types; HIR/middle/session/ty-utils crates support the main privacy analysis code outside the listed files.

## Risks

The tidy alphabetical markers imply dependency ordering is checked by repository tooling. Removing `rustc_macros`, `rustc_errors`, or `rustc_span` would break the listed diagnostics file. Edition changes affect crate-wide language behavior.

## Test/Build Signals

Primary signal is successful compiler workspace build or `cargo check`/rustbuild for `rustc_privacy`. Tidy checks should verify dependency ordering between the tidy markers.
