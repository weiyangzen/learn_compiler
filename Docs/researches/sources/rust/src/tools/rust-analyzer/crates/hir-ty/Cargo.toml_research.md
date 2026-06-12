# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/Cargo.toml

## Purpose

This manifest defines the `hir-ty` crate, rust-analyzer's type-system crate. It declares package metadata, disables doctests for the library, lists runtime and test dependencies, and exposes the `in-rust-tree` feature used when building inside the Rust source tree.

## Important APIs/Data Structures

- `[package]` names the crate `hir-ty`, version `0.0.0`, and delegates repository, authors, edition, license, and rust-version to workspace settings.
- `[lib] doctest = false` disables doctest generation for this library.
- `[dependencies]` includes solver, HIR, MIR, salsa, rustc-ap crates, tracing, arena, hashing, serialization, and local rust-analyzer crates.
- `[dev-dependencies]` adds `expect-test`, `project-model`, `test-utils`, and `test-fixture`.
- `[features] in-rust-tree = ["hir-expand/in-rust-tree"]` forwards the feature to `hir-expand`.
- `[lints] workspace = true` applies workspace lint settings.

## Control Flow

Cargo uses this file to construct the crate graph. Normal builds compile `hir-ty` with its runtime dependencies. Tests additionally compile the dev dependencies used by in-crate test modules. Enabling `in-rust-tree` also enables `hir-expand/in-rust-tree`, which is needed for rustc-private or in-tree integration paths.

## Dependencies

The manifest depends on many workspace-managed crates and local crates. Important local dependencies are `hir-def`, `hir-expand`, `base-db`, `syntax`, `span`, `intern`, `macros`, and `stdx`. Important external/runtime crates include `salsa`, `salsa-macros`, `query-group`, `rustc_apfloat`, `ra-ap-rustc_abi`, `ra-ap-rustc_type_ir`, `ra-ap-rustc_next_trait_solver`, `la-arena`, `triomphe`, `smallvec`, and `thin-vec`.

## Integration Points

This manifest is the build contract between `hir-ty` and the rest of rust-analyzer. The local crate dependencies connect type checking to definitions, macro expansion, base database state, syntax trees, and span information. Dev dependencies support the fixture-driven tests seen in `builtin_derive.rs` and `consteval/tests.rs`.

## Risks

Because versions are mostly workspace-driven, dependency drift in the workspace can break this crate without changes to this file. The comment above tracing dependencies notes they remain runtime dependencies because `setup_tracing` is not isolated to dev-only use. The `in-rust-tree` feature only forwards to `hir-expand`; adding more in-tree assumptions elsewhere would require updating this manifest.

## Test/Build Signals

Primary signals are `cargo check -p hir-ty` and `cargo test -p hir-ty`. Manifest-specific regressions show up as dependency resolution errors, missing features, doctest misconfiguration, or test modules failing to compile due to absent dev dependencies.
