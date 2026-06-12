# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/Cargo.toml

## Purpose
This manifest defines the `hir-def` crate, which is a major rust-analyzer analysis crate for HIR definitions, macro expansion integration, item trees, name resolution support, attributes, and related definition-layer data.

## Important APIs/Data Structures
The manifest sets package metadata, disables doctests, declares a large dependency set, defines feature `in-rust-tree = ["hir-expand/in-rust-tree"]`, applies workspace lints, and adds crate-specific Clippy restrictions through `disallowed-types` and `disallowed-methods`.

## Control Flow
Cargo resolves `hir-def` inside the workspace. The crate builds on lower layers such as `base-db`, `cfg`, `syntax`, `hir-expand`, `tt`, `span`, `intern`, and `syntax-bridge`, plus arena, hash, collection, tracing, salsa, and rustc parser/ABI helper crates.

## Dependencies
External dependencies include `arrayvec`, `bitflags`, `cov-mark`, `drop_bomb`, `either`, `fst`, `indexmap`, `itertools`, `la-arena`, `rustc-hash`, `tracing` with attributes, `smallvec`, `triomphe`, `rustc_apfloat`, `salsa`, `query-group`, `ra-ap-rustc_parse_format`, and `ra-ap-rustc_abi`. Dev dependencies include `expect-test`, `test-utils`, and `test-fixture`.

## Integration Points
`hir-def` consumes the `base-db` crate graph and file inputs researched in this work item and the `cfg` crate's conditional compilation model. Higher HIR and IDE crates depend on `hir-def` for definition data and resolution infrastructure.

## Risks
Because this crate is central and dependency-heavy, manifest changes can cause broad rebuilds and analysis behavior changes. The local lint restrictions reinforce use of fast hash collections and `toolchain::command`; violating them appears during Clippy rather than normal build. The package description appears stale relative to the crate name, so documentation consumers should rely on actual dependencies and source layout.

## Test/Build Signals
`cargo check -p hir-def` validates dependency wiring. `cargo test -p hir-def` exercises definition-layer behavior, with `expect-test` and `test-fixture` providing regression coverage.
