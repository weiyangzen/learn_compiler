# Research: sources/rust/src/tools/rust-analyzer/crates/hir/Cargo.toml

## Purpose

This manifest defines the `hir` crate, described as a high-level object-oriented access layer over Rust code for rust-analyzer. The crate is a facade over lower-level rust-analyzer subsystems, exposing code-model wrappers, diagnostics, display, attributes, and source mapping while depending on definition, expansion, typing, syntax, and database crates.

The manifest disables doctests for the library, which is common for internal crates whose examples are not meant to compile as standalone public API documentation.

## Important APIs/Data Structures

As a Cargo manifest, this file does not define Rust APIs directly. Its important contract is package metadata and dependency structure:

- Package name: `hir`
- Version: `0.0.0`
- Description: high-level object-oriented access to Rust code for rust-analyzer
- Library setting: `doctest = false`
- Feature: `in-rust-tree`, forwarding to `hir-expand/in-rust-tree`
- Workspace lints are enabled through `[lints] workspace = true`

The manifest's dependency graph determines which APIs the crate can re-export or wrap. Key local dependencies include `base-db`, `cfg`, `hir-def`, `hir-expand`, `hir-ty`, `intern`, `stdx`, `syntax`, `tt`, and `span`.

## Control Flow

There is no runtime control flow in this file. Cargo uses the manifest during dependency resolution and crate compilation. The `hir` crate is compiled with workspace package metadata, normal dependencies, dev-dependencies for tests, and the optional `in-rust-tree` feature when requested.

## Dependencies

External workspace dependencies include `rustc-hash`, `either`, `arrayvec`, `itertools`, `serde_json`, `smallvec`, `tracing` with the `attributes` feature, `triomphe`, `la-arena`, and `ra-ap-rustc_type_ir`.

Local dependencies connect `hir` to rust-analyzer internals:

- `base-db` for crate and database basics.
- `cfg` for configuration expressions and options.
- `hir-def` for item definitions, IDs, signatures, nameres, and source maps.
- `hir-expand` for macro expansion and file identity.
- `hir-ty` for type inference, diagnostics, method resolution, display, and solver-facing types.
- `intern`, `stdx`, `syntax`, `tt`, and `span` for shared infrastructure.

Dev-dependencies include `expect-test`, tracing utilities, `test-utils`, `test-fixture`, and `syntax-bridge`.

## Integration Points

This manifest places `hir` above `hir-def`, `hir-expand`, and `hir-ty`, making it the high-level interface crate for clients that should not depend directly on every lower-level subsystem. The feature `in-rust-tree` integrates build behavior with `hir-expand`.

The dependency on `tracing` with attributes aligns with code that uses tracing instrumentation. The dev-dependency set supports snapshot-style and fixture-based tests used across rust-analyzer crates.

## Risks

Because `hir` depends on many internal crates, it can become a broad facade with weak abstraction boundaries. The sibling `db.rs` file explicitly acknowledges that re-exporting lower-level databases breaks abstraction somewhat, and this manifest enables that coupling by depending on those crates directly.

Changes to workspace dependency versions, feature names, or local crate splits can break this manifest. The `in-rust-tree` feature is a pass-through feature, so it must stay aligned with `hir-expand`.

## Test/Build Signals

Cargo build signals are dependency resolution, feature resolution, lint configuration, and library compilation. The disabled doctest setting means documentation examples are not a validation signal for this crate. The dev-dependencies show that tests for this crate are expected to use fixtures, expect snapshots, tracing setup, and syntax bridging.
