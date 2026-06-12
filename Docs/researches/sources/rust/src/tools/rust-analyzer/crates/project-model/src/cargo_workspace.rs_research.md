# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/src/cargo_workspace.rs

## Purpose
This file models a Cargo workspace from `cargo metadata`, including packages, targets, dependencies, metadata fetch commands, target-directory behavior, feature configuration, and workspace-level queries used by rust-analyzer.

## Important APIs and Data Structures
- `CargoWorkspace` stores package and target arenas, roots, manifest path, environment, sysroot flag, virtual-workspace status, and rustc-private requirement.
- `CargoConfig`, `CargoMetadataConfig`, `CargoFeatures`, `RustLibSource`, and `TargetDirectoryConfig` describe user/tooling configuration for metadata and build invocations.
- `PackageData`, `TargetData`, `PackageDependency`, `DepKind`, `TargetKind`, and `RustAnalyzerPackageMetaData` mirror relevant Cargo metadata fields.
- `FetchMetadata` constructs and executes `cargo metadata`, including no-deps prefetch, progress reporting, lockfile-copy handling, target filters, cargo-script support, and fallback behavior.

## Control Flow
`CargoWorkspace::new` sorts metadata packages by ID, allocates packages and targets, maps Cargo editions and target kinds, rewrites Cargo script bin roots back to the original script manifest, builds dependency lists from resolve nodes, records active features, and computes transitive workspace-member dependencies. Query methods then expose packages, target lookup by root, roots, manifest, target directory, unique package flags, parent manifests, workspace features, environment, sysroot status, and rustc-private requirement.

`FetchMetadata::new` creates a `cargo_metadata::MetadataCommand` using the sysroot-selected Cargo binary and environment, applies feature settings, current directory, unstable extra args, metadata extra args, cargo-script flags, target filters, and an initial `--no-deps` metadata run. `FetchMetadata::exec` optionally returns the no-deps result, otherwise applies copied lockfile settings, `--locked`, unstable options, streams Cargo output as progress, parses JSON metadata from stdout, and falls back to the no-deps result if full metadata fails.

## Dependencies
This file depends on `cargo_metadata`, `la_arena`, `paths`, `base_db::Env`, `serde_json`, `serde_derive`, `span::Edition`, `stdx::process::spawn_with_streaming_output`, `toolchain`, `triomphe::Arc`, `CfgOverrides`, `ManifestPath`, `Sysroot`, and lockfile helpers from `cargo_config_file`.

## Integration Points
`CargoWorkspace` is a central input to `ProjectWorkspace` lowering and build-script execution. `CargoConfig` is shared with build-dependency discovery. `FetchMetadata` is used by sysroot loading and normal workspace discovery. The `package.metadata.rust-analyzer.rustc_private` flag feeds rustc-private handling.

## Risks
The model assumes absolute paths from `cargo metadata`. Cargo metadata schema changes, unknown target kinds, or unsupported editions can degrade behavior. Full metadata fallback to no-deps keeps analysis partially working but may hide dependency-resolution failures behind stored metadata errors. Lockfile copying and `-Z` flags depend on version thresholds and nightly override env vars. Transitive workspace dependency saturation must avoid cycles, which the visited set handles.

## Test and Build Signals
`src/tests.rs` exercises metadata-to-crate-graph behavior with fixture JSON, cfg overrides, de-duplication, and sysroot loading. Runtime signals include progress strings from `cargo metadata`, parsed metadata, fallback error storage, and populated package/target arenas.
