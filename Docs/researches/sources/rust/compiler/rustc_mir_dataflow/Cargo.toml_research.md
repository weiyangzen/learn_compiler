# Research: sources/rust/compiler/rustc_mir_dataflow/Cargo.toml

## Purpose
This manifest declares the `rustc_mir_dataflow` compiler crate. The crate hosts MIR dataflow analyses and related utilities, including the debug-info local collection file in this work item.

## Important APIs and Data Structures
The manifest defines package metadata:

- `name = "rustc_mir_dataflow"`
- `version = "0.0.0"`
- `edition = "2024"`

Its dependency list is bounded by tidy alphabetical comments and includes external crates `polonius-engine`, `regex`, `smallvec`, and `tracing`, plus internal compiler crates such as `rustc_abi`, `rustc_data_structures`, `rustc_errors`, `rustc_graphviz`, `rustc_hir`, `rustc_index`, `rustc_macros`, `rustc_middle`, and `rustc_span`.

## Control Flow
There is no runtime control flow in the manifest. Cargo uses it to resolve crate dependencies and edition settings when building `rustc_mir_dataflow`.

## Dependencies
The dependency set indicates that this crate performs MIR-oriented analysis with graph rendering, index data structures, diagnostics, HIR and middle IR access, Polonius integration, regex use, small-vector storage, and tracing instrumentation.

The local path dependencies tie the crate to adjacent rustc compiler crates in `sources/rust/compiler`.

## Integration Points
The manifest integrates `rustc_mir_dataflow` into the compiler workspace build. Source files under `rustc_mir_dataflow/src`, including `debuginfo.rs`, can rely on the listed crates.

The `tidy-alphabetical-start` and `tidy-alphabetical-end` comments integrate with Rust's tidy checks that enforce dependency ordering.

## Risks
Adding dependencies out of alphabetical order can fail tidy. Removing internal dependencies can break modules not visible in this subset. Changing the edition can affect parsing and lint behavior across the crate.

External dependency version changes can alter APIs or minimum supported behavior for dataflow components.

## Test and Build Signals
Primary signals are `cargo check` or the rustc bootstrap build for `rustc_mir_dataflow`, plus tidy checks for manifest ordering.

Dependency-related failures will appear as unresolved imports, feature mismatches, lockfile resolution issues, or tidy errors.
