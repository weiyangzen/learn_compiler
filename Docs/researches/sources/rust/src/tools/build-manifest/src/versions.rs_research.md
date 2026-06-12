# Research: sources/rust/src/tools/build-manifest/src/versions.rs

## Purpose

`versions.rs` models distributable package kinds and extracts version/git metadata from built tarballs. It centralizes archive naming, target coverage, preview component naming, and whether a package shares the Rust compiler version.

## Important APIs and Data Structures

The macro-generated `PkgType` enum covers Rust, rust-src, rustc, std, docs, tools, codegen backends, gcc, enzyme, and preview components. `VersionInfo` records optional version, optional git commit, and presence. `Versions` provides `new`, `channel`, `version`, `archive_name`, `tarball_name`, and `rustc_version`.

## Control Flow

`Versions::version` maps packages that use the compiler version back to `PkgType::Rust`, caches metadata, and calls `load_version_from_tarball`. Tarball loading tries `.xz` then `.gz` for the default target, opens the archive, scans top-level `version` and `git-commit-hash` entries, and short-circuits once both are found.

## Dependencies

The module uses `tar`, `flate2`, `xz2`, `anyhow`, filesystem IO, and generated target arrays from the crate root. It includes `src/version` at compile time for stable and dev archive naming.

## Integration Points

`main.rs` uses `PkgType::all`, `targets`, `manifest_component_name`, `use_docs_fallback`, and archive naming to populate every manifest package and artifact. Package naming must match dist artifact names produced by the Rust build.

## Risks

Adding a package requires updating several match arms: preview status, version ownership, target coverage, and nightly-only logic in `main.rs`. Missing default-target tarballs make a package appear absent, so metadata extraction depends on the default target being representative.

## Test and Build Signals

Useful signals include correct archive names for stable, beta, nightly, and dev channels; successful metadata extraction from both gzip and xz tarballs; cached version reuse; and manifest package sets matching produced dist artifacts.
