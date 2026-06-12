# Research: sources/rust/src/tools/build-manifest/src/main.rs

## Purpose

`main.rs` is the executable entry point for Rust distribution manifest generation. It reads dist artifacts, computes package availability, profiles, artifacts, renames, checksums, and writes `channel-rust-*` metadata files consumed by rustup and release infrastructure.

## Important APIs and Data Structures

The central type is `Builder`, which owns `Versions`, `Checksums`, shipped-file tracking, input/output paths, the S3 base URL, and the release date. Important helpers include `build_manifest`, `package`, `rust_package`, `target_host_combination`, `add_profiles_to`, `add_artifacts_to`, `write_channel_files`, and `write_shipped_files`.

## Control Flow

`main` configures Rayon thread count from `BUILD_MANIFEST_NUM_THREADS`, parses positional arguments, initializes `Builder`, and calls `build`. `build` constructs a manifest, writes channel aliases for nightly/beta/stable, optionally records shipped files, and persists the checksum cache. Package construction iterates `PkgType::all`, handles nightly-only filtering, docs fallback targets, and rustup component/extension wiring.

## Dependencies

This file depends on local `checksum`, `manifest`, and `versions` modules, generated `targets.rs`, `toml`, `rayon`, filesystem APIs, and environment variables. It also relies on target lists such as `HOSTS`, `TARGETS`, `MINGW`, and `MSI_INSTALLERS` from build-time generation.

## Integration Points

The output TOML and companion date/commit files are release-channel inputs for rustup. The `rust` aggregate package integrates all component manifests and profiles, while `BUILD_MANIFEST_SHIPPED_FILES_PATH` provides a side output for release audit or upload tooling.

## Risks

Manifest compatibility is sensitive to component names, preview renames, profile membership, and target availability. Incorrect nightly-only filtering could expose unsupported components on stable/beta. Docs fallback order matters because generic fallbacks can mask more specific host choices.

## Test and Build Signals

Strong signals are successful generation for stable, beta, nightly, and try-build artifact sets; valid TOML serialization after checksums are filled; expected channel alias files; and rustup accepting generated manifests across host and target combinations.
