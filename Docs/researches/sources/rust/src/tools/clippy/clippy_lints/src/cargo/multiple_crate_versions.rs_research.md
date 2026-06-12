# Research: sources/rust/src/tools/clippy/clippy_lints/src/cargo/multiple_crate_versions.rs

## Purpose
This file implements duplicate dependency-version reporting for the `MULTIPLE_CRATE_VERSIONS` lint.

## Important APIs/data structures
The main API is `pub(super) fn check(cx, metadata, allowed_duplicate_crates)`. It uses `cargo_metadata::{Metadata, Node, Package, PackageId}`, groups packages by name with `itertools::Itertools`, and filters names present in the configured allow set. `is_normal_dep` recursively checks whether a package is reachable from the local package through normal dependency edges.

## Control flow
The checker sorts cloned package metadata by name, finds the local package ID while accounting for dash-to-underscore crate-name differences, and groups non-allow-listed packages by package name. A duplicate group is reported only when it contains more than one package and every duplicate version is a normal dependency reachable from the local package. The diagnostic reports the crate name and sorted versions so users can identify dependency graph bloat.

## Dependencies
It depends on full `cargo_metadata` output, not `no_deps`, because duplicates can arise through transitive dependencies. It uses rustc `LateContext`, `DUMMY_SP`, Clippy diagnostics, and the allow-list supplied by `cargo/mod.rs`.

## Integration points
`Cargo::check_crate` invokes this only for the with-dependencies lint group and only after checking whether `MULTIPLE_CRATE_VERSIONS` is allowed at the crate root.

## Risks
Duplicate versions may be caused by upstream dependencies and not directly fixable. Metadata resolution can vary with features, target configuration, and lockfile state. The normal-dependency reachability filter intentionally ignores duplicates that only appear through non-normal dependency kinds, so dependency-kind classification is important.

## Test/build signals
Useful tests include direct duplicates, transitive duplicates, allow-listed crates, single-version crates, and metadata with renamed packages. Build signals include compatibility with `cargo_metadata` resolved graph structures.
