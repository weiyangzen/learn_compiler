# Research: sources/rust-clippy/clippy_lints/src/cargo/multiple_crate_versions.rs

## Purpose

`cargo/multiple_crate_versions.rs` implements `MULTIPLE_CRATE_VERSIONS`, warning when the dependency graph contains multiple normal-dependency versions of the same crate.

## Important APIs/Data Structures

The entry point is `check(cx, metadata, allowed_duplicate_crates)`. Helper `is_normal_dep(nodes, local_id, dep_id)` recursively determines whether a package is reachable through normal dependency edges. It uses `cargo_metadata::{Metadata, Node, Package, PackageId, DependencyKind}`.

## Control Flow

`check` finds the local package id by comparing Cargo package names to the local crate name with dashes mapped to underscores. It groups packages by name, skips configured allowed duplicates, and for each duplicate group verifies all versions are normal dependencies reachable from the local crate. It then emits one diagnostic listing sorted versions.

## Dependencies

Dependencies include `cargo_metadata`, Clippy diagnostics, `itertools::Itertools`, `FxHashSet`, rustc local crate id APIs, `LateContext`, and `DUMMY_SP`.

## Integration Points

This module is called from `Cargo::check_crate` only after full dependency metadata is available. It is intentionally separated from no-deps cargo lints.

## Risks

Risks include recursive graph traversal cost, package-name normalization mismatches, and ignoring duplicate crates that are only build/dev/transitive in non-normal ways. Diagnostics are not attached to manifest dependency spans.

## Test/Build Signals

Build signals are successful use of cargo metadata resolve nodes. Tests should cover duplicate normal dependencies, allowed duplicates, dash-to-underscore local names, dev/build-only duplicates, transitive normal dependencies, and missing resolve data.
