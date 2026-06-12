# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/elided_lifetimes_in_path.rs

## Purpose
This handler reports hidden lifetime parameters in paths, either as a lint or as a hard error depending on context.

## Important APIs/Data Structures
`elided_lifetimes_in_path` consumes `hir::ElidedLifetimesInPath`, whose `hard_error` flag chooses between rustc hard error `E0726` and rustc lint `elided_lifetimes_in_paths`.

## Control Flow
The handler branches on `d.hard_error`, builds the corresponding diagnostic code and message, and points at `d.generics_or_segment`.

## Dependencies
It depends on `Diagnostic`, `DiagnosticCode`, `DiagnosticsContext`, and HIR's lifetime diagnostic payload.

## Integration Points
It is part of the type/lifetime diagnostics pipeline and mirrors rustc behavior where async functions and impl positions are hard errors while configured lint contexts can be warnings.

## Risks
Correct severity depends entirely on HIR's `hard_error` classification. The handler itself does not attach a fix to insert `'_`.

## Test/Build Signals
Tests cover function arguments/returns under `#![warn(elided_lifetimes_in_paths)]`, async functions, explicit `'_` cases, inherent impls, and trait impls.
