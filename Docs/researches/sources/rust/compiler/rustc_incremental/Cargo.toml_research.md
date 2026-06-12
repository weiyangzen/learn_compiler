# Research: sources/rust/compiler/rustc_incremental/Cargo.toml

## Purpose

This manifest defines the `rustc_incremental` compiler crate. The crate provides support for serializing, loading, validating, and managing incremental compilation dependency graph state and related cache artifacts. It is an internal Rust compiler crate with version `0.0.0` and edition `2024`.

## Important APIs/data structures

The manifest itself does not define Rust APIs, but it declares the crate identity and dependency surface that make the source modules build. The package name `rustc_incremental` aligns with `src/lib.rs`, which exports the public entry points used elsewhere in the compiler: dependency graph setup, query cache loading, work product index saving, work product copying, and session directory finalization.

The direct external crates are `rand` and `tracing`. All other dependencies are sibling rustc crates: `rustc_data_structures`, `rustc_errors`, `rustc_fs_util`, `rustc_graphviz`, `rustc_hashes`, `rustc_hir`, `rustc_macros`, `rustc_middle`, `rustc_serialize`, `rustc_session`, and `rustc_span`.

## Control flow

Cargo uses this file to compile `rustc_incremental` as a library crate. There are no build scripts, feature flags, binaries, examples, or tests declared here. The compiler source tree wiring supplies the rest of the build context.

The tidy comments around dependencies indicate that the dependency list is expected to remain alphabetically sorted by rustc tooling conventions.

## Dependencies

The dependency list matches the responsibilities seen in the crate sources:

- `rustc_middle`, `rustc_hir`, `rustc_span`, and `rustc_session` provide compiler session, HIR, dep graph, and type context types.
- `rustc_serialize`, `rustc_hashes`, and `rustc_data_structures` support on-disk encoding and deterministic maps/sets.
- `rustc_fs_util` supports link-or-copy filesystem operations for cache directories.
- `rustc_graphviz` supports debug graph dumps.
- `rustc_errors` and `rustc_macros` support structured diagnostics.
- `rand` generates unique incremental session directory names.
- `tracing` supports debug instrumentation.

## Integration points

The manifest integrates this crate into the rustc workspace dependency graph. Other compiler crates can depend on `rustc_incremental` and call exports from `src/lib.rs`, while `rustc_incremental` depends downward on session, middle, HIR, serialization, and utility crates.

Because it uses path dependencies rather than published versions for rustc crates, this crate is tightly coupled to the checked-out compiler tree.

## Risks

Dependency changes can have broad compile-time and layering effects. Adding dependencies may violate rustc crate layering expectations or tidy ordering. Removing a dependency can break modules that are not visible from the manifest alone. Updating `rand` or `tracing` affects behavior or compatibility outside this subset.

The edition is `2024`, so source changes in this crate are compiled under Rust 2024 rules. That matters for pattern ergonomics and other edition-sensitive behavior.

## Test/build signals

The manifest-level signal is whether `rustc_incremental` compiles in the larger rustc workspace. Tidy should accept dependency ordering between `# tidy-alphabetical-start` and `# tidy-alphabetical-end`. Unit tests declared inside modules, such as `persist::fs::tests`, are built through this crate rather than through manifest-specific test targets.
