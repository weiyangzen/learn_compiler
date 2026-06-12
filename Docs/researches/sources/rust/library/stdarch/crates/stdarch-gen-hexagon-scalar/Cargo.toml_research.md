# Research: sources/rust/library/stdarch/crates/stdarch-gen-hexagon-scalar/Cargo.toml

## Purpose

`Cargo.toml` defines the `stdarch-gen-hexagon-scalar` generator crate manifest. It identifies the crate, license, edition, authorship, and its direct dependency set for building Hexagon scalar stdarch generation tooling.

## Important APIs and Data Structures

- Package metadata: `name = "stdarch-gen-hexagon-scalar"`, `version = "0.1.0"`, Rust Project authorship, dual `MIT OR Apache-2.0` license, and `edition = "2021"`.
- Dependency metadata: the crate depends directly on `regex = "1.10"`.
- There are no Rust APIs or data structures in this manifest itself; it is build configuration consumed by Cargo.

## Control Flow

Cargo reads this manifest before compiling the crate. It resolves the package identity, applies the 2021 edition to crate sources, and includes `regex` in the dependency graph for source files under the same crate.

## Dependencies

The only listed direct dependency is `regex` version `1.10`. The manifest has no build-dependencies, dev-dependencies, features, binary targets, library target overrides, or workspace metadata in this file.

## Integration Points

This manifest integrates the Hexagon scalar generator crate with Cargo and the broader stdarch workspace layout. The sibling source files in the crate can rely on the 2021 edition and the `regex` crate. Any workspace-level configuration outside this file may further affect compilation, but this report is limited to the listed manifest content.

## Risks

The dependency set is intentionally minimal; any source code needing additional crates must update the manifest. With no explicit targets, Cargo uses conventional target discovery, so file layout must match Cargo defaults. With no feature flags or dev-dependencies, optional behavior and crate-local tests cannot rely on manifest-declared extras unless added later.

## Test and Build Signals

Build signals are Cargo successfully loading the manifest, resolving `regex 1.10`, and compiling the crate sources under Rust 2021 rules. Manifest-specific failure signals would include dependency resolution errors, source code importing undeclared crates, or target discovery failures if expected conventional files are missing or renamed.
