# Research: sources/rust/compiler/rustc_data_structures/src/temp_dir.rs

## Purpose

`temp_dir.rs` wraps `tempfile::TempDir` so compiler code can decide whether a temporary directory should be deleted or kept when the wrapper is dropped, especially on error paths.

## Important APIs/Data Structures

`MaybeTempDir` contains a `ManuallyDrop<TempDir>` and a `keep` flag. It exposes `MaybeTempDir::new`, implements `Drop`, and implements `AsRef<Path>`.

## Control Flow

Construction stores the provided `TempDir` and deletion policy. On drop, the wrapper manually takes the `TempDir`. If `keep` is true it calls `TempDir::keep`, intentionally preserving the directory; otherwise the `TempDir` falls through its normal drop behavior and removes the directory.

## Dependencies

The file depends on `std::mem::ManuallyDrop`, `std::path::Path`, and the external `tempfile::TempDir`.

## Integration Points

Compiler components that create temporary outputs can return or hold `MaybeTempDir` to avoid losing artifacts during failure reporting, while still exposing the path through `AsRef<Path>`.

## Risks

The destructor uses `ManuallyDrop::take`, so it must ensure the inner value is not accessed again. `TempDir::keep` errors are intentionally ignored, which is appropriate for best-effort preservation but can hide filesystem failures.

## Test/Build Signals

Build success checks the wrapper against the current `tempfile` API. Tests should cover both deletion and keep-on-drop behavior, including path access before drop and failure-tolerant keep behavior.
