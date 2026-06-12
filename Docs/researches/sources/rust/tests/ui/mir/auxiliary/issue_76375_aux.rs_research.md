# Research: sources/rust/tests/ui/mir/auxiliary/issue_76375_aux.rs

## Purpose
- This auxiliary crate supplies callable items for MIR tests that need an external crate boundary.

## Important APIs/Data Structures
- Functions: `copy_prop`, `dest_prop`.

## Control Flow
- The test reaches MIR building, optimization, or validation through a compact Rust program whose observable signal is compile success, expected diagnostics, or runtime behavior.

## Dependencies
- Standard/core library touchpoints include `String`.

## Integration Points
- Acts as an auxiliary crate compiled before dependent UI tests, so exported items and optimization attributes are the integration surface.

## Risks
- MIR optimization regressions can be silent unless the compiletest mode, panic pattern, or inline annotations continue to exercise the intended pass.
- As a regression test, its narrow shape may encode a historical compiler bug rather than broad language coverage.

## Test/Build Signals
- The compile flags are `-Z mir-opt-level=3`, which are part of the behavior under test.
- The edition directive fixes parsing and lowering to edition `2018`.
