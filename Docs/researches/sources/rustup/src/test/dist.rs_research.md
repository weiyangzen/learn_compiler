# Research: sources/rustup/src/test/dist.rs

## Purpose

This file builds file-backed mock Rust distribution servers for tests. It can create rust-installer package directories, compress them into tarballs, write hashes, and emit both v1 directory-list manifests and v2 TOML manifests with package, target, component, rename, and profile metadata.

## Important APIs/Data Structures

- `DistContext` creates temporary package/install/prefix/temp contexts for lower-level distribution and component tests.
- `Release` describes channel/date/version/hash availability for high-level scenario construction.
- `MockDistServer` owns a root path and a list of `MockChannel` definitions, then writes the distribution tree.
- `MockChannel` contains channel name, date, packages, and component renames.
- `MockPackage`, `MockTargetedPackage`, and `MockComponent` model packages, target availability, installer payloads, and component relationships.
- `RlsStatus` controls whether `rls` is available, unavailable, or renamed to `rls-preview`.
- `MockManifestVersion` selects v1 and/or v2 manifest output.
- `change_channel_date` rewires top-level channel files to an archived date.

## Control Flow

`MockChannel::new` starts from `MockInstallerBuilder` payloads for `rust-std`, `rustc`, `cargo`, docs, source, analysis, RLS, and combined `rust`, then converts them into package metadata. It adds required and extension components to the combined `rust` package and records renames when RLS is modeled as `rls-preview`.

`MockDistServer::write` creates the root directory, builds all package archives for each channel, collects their hashes, and writes requested manifest versions. `build_target_package` creates an installer directory, uses a global tarball cache keyed by package/target/format, creates `.tar.gz`, `.tar.xz`, or `.tar.zst` archives, writes `.sha256`, and hard-links `rust` installers into the top-level dist directory for v1 compatibility.

`write_manifest_v2` constructs a `Manifest` with package targets and hashed binaries for each enabled compression kind, component lists, renames, and profile defaults. `write_manifest_v1` emits the legacy installer listing for the combined `rust` package.

## Dependencies

This code depends on rustup distribution types from `crate::dist`, including `Manifest`, `Package`, `TargetedPackage`, `Component`, `Profile`, `InstallPrefix`, `Transaction`, and `DirectoryPackage`. It uses `flate2`, `xz2`, `zstd`, `tar`, and `walkdir` to create archives, plus test helpers for host/cross target names and SHA creation.

## Integration Points

`clitools::Scenario::write_to` constructs `Release` values and calls into `MockDistServer`. CLI tests then point `RUSTUP_DIST_SERVER` at the generated root. `DistContext` is used by lower-level installer/component tests that need a temporary package plus `Transaction` and `Components`.

## Risks

The tarball cache is global and keyed on cloned package definitions; stale keys or incomplete target metadata could cause mismatched archive contents. Hard links are used extensively and can fail on filesystems with limitations. `available: false` packages still have manifest entries but empty binaries, so tests must distinguish unavailable target metadata from missing files. Compression output and hashes are part of manifest correctness, so adding formats or changing archive layout affects many tests.

## Test/Build Signals

Good signals include successful CLI installs/updates against all `Scenario` variants, v1/v2 manifest parsing, component list output, unavailable component warnings, and hash validation. Failures usually surface as missing archive files, manifest hash mismatches, unknown component/target errors, or snapshot changes in tests that install `nightly`, `stable`, RLS, or cross targets.
