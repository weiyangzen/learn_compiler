# Research: sources/rust/src/tools/features-status-dump/Cargo.toml

## Purpose

Declares the `features-status-dump` CLI package that serializes Rust language and library feature status into JSON.

## Important APIs/Data Structures

The manifest sets edition 2021, package license, and dependencies on `anyhow`, `clap` derive, `serde`, `serde_json`, and the local `tidy` crate with `build-metrics`.

## Control Flow

Cargo uses this manifest to build `src/main.rs`, where clap derives the CLI and tidy collectors provide the feature data.

## Dependencies

Depends on the local Rust repository's `tidy` crate and serde/clap ecosystem crates.

## Integration Points

Used by Rust infrastructure to dump feature status for build metrics or documentation consumers.

## Risks

The dependency on `tidy` internals means changes in tidy feature collection APIs can break this tool.

## Test/Build Signals

Build signals are cargo dependency resolution and compilation against the local tidy crate.
