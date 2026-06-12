# Research: sources/rust/src/tools/bump-stage0/src/main.rs

## Purpose

`main.rs` implements the `bump-stage0` tool, which refreshes Rust bootstrap compiler and nightly rustfmt metadata in `src/stage0`. It downloads channel manifests, records manifest hashes, extracts component checksums, and rewrites the generated stage0 section.

## Important APIs and Data Structures

`Tool` holds parsed `Stage0Config`, channel, optional compiler/rustfmt dates, parsed compiler version, and collected checksums. `Channel`, local `Manifest` structs, `VersionMetadata`, `fetch_manifest`, `http_get`, `detect_compiler`, `detect_rustfmt`, and `collect_checksums` are the core APIs.

## Control Flow

`main` accepts optional compiler and rustfmt date arguments, constructs `Tool`, and calls `update_stage0_file`. The tool reads `src/ci/channel` and `src/version`, preserves editable config fields from the existing stage0 file, detects the correct bootstrap compiler channel, optionally detects nightly rustfmt, gathers checksums for compiler/rustfmt components and artifacts, then writes `src/stage0`.

## Dependencies

The implementation depends on `build_helper::stage0_parser`, `curl`, `sha2`, `hex`, `indexmap`, `serde`, `toml`, filesystem IO, and the remote distribution server configured in `src/stage0`.

## Integration Points

The generated file feeds Rust bootstrap downloads. It expects channel manifests with `pkg.rust`, component target URLs/hashes, and artifact checksums matching the `dist_server` prefix.

## Risks

Network failures, malformed manifests, unsupported channels, or URLs outside `dist_server` stop the update. Stable and beta compiler version selection subtracts one minor version, so version parsing and train assumptions are critical.

## Test and Build Signals

Signals include successful tool execution, stable deterministic `src/stage0` output, valid manifest SHA-256 values, complete checksums for `rustc`, `rust-std`, `cargo`, `clippy-preview`, and nightly `rustfmt-preview`, plus bootstrap successfully downloading the recorded artifacts.
