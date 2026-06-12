# Research: sources/rust/src/tools/generate-copyright/Cargo.toml

## Purpose

Declares the `generate-copyright` bootstrap tool that renders copyright/license manifests for the Rust toolchain.

## Important APIs/Data Structures

The manifest sets edition 2021 and depends on `anyhow`, `askama`, `cargo_metadata`, `serde`, `serde_json`, and `thiserror`.

## Control Flow

Cargo builds the main binary and the `cargo_metadata` helper module with Askama templates expected under the crate's template directory.

## Dependencies

Depends on Cargo metadata APIs, serde JSON parsing, and Askama compile-time template discovery.

## Integration Points

Used by bootstrap through environment variables to produce toolchain and libstd copyright HTML files.

## Risks

Template availability and cargo_metadata version compatibility are critical. This package assumes bootstrap supplies all required environment paths.

## Test/Build Signals

Build signals include Askama template compilation and cargo dependency resolution; runtime signals include successful generation under `x.py run generate-copyright`.
