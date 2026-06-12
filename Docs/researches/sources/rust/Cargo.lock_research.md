# Research: sources/rust/Cargo.lock

## Purpose

`Cargo.lock` is the generated dependency resolution snapshot for the Rust workspace. It records exact crate versions, registry sources, checksums, and inter-package dependency edges so repeated builds resolve the same package graph. The file declares lockfile `version = 4` and contains 659 package entries. In this snapshot, 534 packages come from the crates.io registry and 125 package entries have no `source`, which identifies local workspace crates or path-resolved packages inside the checkout.

## Important APIs/Data Structures

The primary data structure is Cargo's TOML lockfile schema: repeated `[[package]]` tables with `name`, `version`, optional `source`, optional `checksum`, and optional `dependencies`. Registry dependencies use `source = "registry+https://github.com/rust-lang/crates.io-index"` plus a `checksum`. Local compiler and tool crates, such as `rustc_driver`, `rustc_middle`, `compiletest`, `miri`, `rustdoc`, `clippy`, `tidy`, and `x`, are represented without a registry source.

Dependency arrays are string identifiers. When multiple versions of a crate are present, dependency strings include a version suffix, such as the lockfile's multiple `annotate-snippets`, `cargo-platform`, `cargo_metadata`, `rustc-hash`, `object`, `windows-sys`, and `unicode-width` variants.

## Control Flow

The file has no runtime control flow. Its operational flow is consumed by Cargo: parse lockfile version, load all package tables, match workspace/package requirements to locked versions, verify registry checksums, then build the selected dependency graph. Local packages form the compiler and toolchain layers; registry packages supply reusable libraries for parsing, diagnostics, terminal output, compression, platform access, templating, and test support.

## Dependencies

The lockfile depends on `Cargo.toml` manifests for package requirements and on the crates.io index for registry package identities. It also depends on Cargo's lockfile format version 4 support. Because the listed `Cargo.toml` excludes some directories from the workspace, this lockfile primarily captures the included workspace members and their third-party dependencies, not every source tree under `sources/rust`.

## Integration Points

The lockfile integrates with workspace builds, CI, bootstrap tooling, rustdoc, clippy, miri, compiletest, license collection, and packaging tools by stabilizing their shared dependency graph. It is also an input to dependency auditing, license metadata collection, and reproducibility checks. The no-source package entries align with workspace members and internal compiler crates listed or implied by the workspace manifest.

## Risks

Manual edits are high risk because Cargo treats this as generated state. Stale entries can keep unused crates visible to audits, while missing or incorrect entries can break reproducible builds. Duplicate major/minor crate versions increase dependency surface and can matter for security or license review. Registry checksum mismatches are build-stopping integrity failures. Local package entries without checksums rely on the repository contents, so source changes must be reviewed through the corresponding manifests and code.

## Test/Build Signals

The strongest signal is whether Cargo accepts the lockfile and builds selected workspace packages without re-resolving unexpectedly. Useful checks include `cargo metadata --locked`, `cargo check --locked -p <package>`, and project-specific bootstrap commands that invoke Cargo with locked dependencies. Any lockfile change should be treated as a dependency graph change and reviewed alongside the manifest change that caused it.
