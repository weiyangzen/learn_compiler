# Research: sources/rust/src/tools/rust-analyzer/crates/base-db/src/target.rs

## Purpose
This file defines a small target-information model used by base database crate metadata. It captures only the architecture and data layout details rust-analyzer needs.

## Important APIs/Data Structures
`Arch` enumerates `Wasm32`, `Wasm64`, and `Other`. `TargetData` contains `data_layout: Box<str>` and `arch: Arch`. `TargetLoadError` wraps an `Arc<str>` and implements `Debug`, `Display`, `Error`, and conversions from `String` and `&str`. `TargetLoadResult` is an alias for `Result<TargetData, TargetLoadError>`.

## Control Flow
Target loading happens outside this file. Loaded data is represented as `TargetData`; failures are converted into `TargetLoadError`. `CrateWorkspaceData` in `lib.rs` stores `Result<TargetData, TargetLoadError>` for workspace-level crate metadata.

## Dependencies
The file depends only on `std::fmt`, `std::error::Error`, and `triomphe::Arc`.

## Integration Points
`CrateWorkspaceData` embeds this result and shares it across crates in a workspace. Analysis code can branch on WebAssembly targets or data layout without depending on the full target-spec loading implementation.

## Risks
The `Arch` enum is intentionally incomplete, so consumers must treat `Other` as the default for most targets. Error messages are opaque strings, so structured recovery must happen before conversion into `TargetLoadError`.

## Test/Build Signals
Compilation of `base-db` validates trait implementations and type visibility. End-to-end target handling is tested by project loading paths that populate `CrateWorkspaceData`.
