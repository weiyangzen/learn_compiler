# Research: sources/rust/src/tools/clippy/tests/ui/seek_from_current.rs
## Purpose
- This source is a focused Clippy UI coverage for `seek_from_current`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 20 expects `seek_from_current` near `f.seek(SeekFrom::Current(0))?;`.

## Important APIs/Data Structures
- Primary lint surface: `seek_from_current`.
- Imports and external crates: `use std::fs::File`, `use std::io::{self, Seek, SeekFrom, Write}`.
- Defined functions, types, constants, or macros include `_msrv_1_50`, `_msrv_1_51`, `main`.
- Important APIs and operations exercised include `_msrv_1_50`, `File::create`, `f.write_all`, `f.seek`, `SeekFrom::Current`, `_msrv_1_51`, `main`.

## Control Flow
- Top-level flow is organized around ``_msrv_1_50`, `_msrv_1_51`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Rust dependencies are visible through imports: `use std::fs::File`, `use std::io::{self, Seek, SeekFrom, Write}`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use std::fs::File`, `use std::io::{self, Seek, SeekFrom, Write}`.

## Risks
- MSRV-gated suggestions can regress if the minimum-version attributes or stabilization boundaries change.
- Expected behavior is tied to ``seek_from_current``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 1 `//~` expectation marker(s) for `seek_from_current`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

