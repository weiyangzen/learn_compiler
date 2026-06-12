# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/expected_array_or_slice_pat.rs

## Purpose
This handler reports array or slice patterns applied to values whose type is neither an array nor a slice.

## Important APIs/Data Structures
`expected_array_or_slice_pat` consumes `hir::ExpectedArrayOrSlicePat` and uses `HirDisplay` to include the found type in rustc hard error `E0529`.

## Control Flow
The handler formats `expected an array or slice, found ...`, points at `d.pat`, and marks the diagnostic stable.

## Dependencies
It depends on `hir::HirDisplay`, crate diagnostic helpers, and the display target from `DiagnosticsContext`.

## Integration Points
HIR provides the inferred type and pattern pointer; this renderer produces the final IDE-facing diagnostic.

## Risks
Message quality depends on type display fidelity. The file does not attempt recovery or fixes.

## Test/Build Signals
Tests cover array patterns in function parameters and let bindings against `i32`.
