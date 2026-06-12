# Research: sources/rust/tests/ui/mir/auxiliary/static_fnptr.rs

## Purpose
- This auxiliary crate supplies callable items for MIR tests that need an external crate boundary.

## Important APIs/Data Structures
- Functions: `foo`, `bar`.

## Control Flow
- The test reaches MIR building, optimization, or validation through a compact Rust program whose observable signal is compile success, expected diagnostics, or runtime behavior.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points
- Acts as an auxiliary crate compiled before dependent UI tests, so exported items and optimization attributes are the integration surface.

## Risks
- MIR optimization regressions can be silent unless the compiletest mode, panic pattern, or inline annotations continue to exercise the intended pass.

## Test/Build Signals
- The compile flags are `-O`, which are part of the behavior under test.
