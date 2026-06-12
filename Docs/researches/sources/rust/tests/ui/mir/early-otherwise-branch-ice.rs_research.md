# Research: sources/rust/tests/ui/mir/early-otherwise-branch-ice.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Changes in https://github.com/rust-lang/rust/pull/129047 lead to several mir-opt ICE regressions, this test is added to make sure this does not regress.

## Important APIs/Data Structures
- Functions: `poll`.

## Control Flow
- Pattern matching drives variant discrimination, method-path parsing, or dataflow over branch-sensitive places.
- The test reaches MIR building, optimization, or validation through a compact Rust program whose observable signal is compile success, expected diagnostics, or runtime behavior.

## Dependencies
- Imports include `std::task::Poll`.
- Standard/core library touchpoints include `Option`.

## Integration Points
- Integrates with rustc MIR construction, optimization, validation, and codegen-facing regression coverage.

## Risks
- MIR optimization regressions can be silent unless the compiletest mode, panic pattern, or inline annotations continue to exercise the intended pass.

## Test/Build Signals
- `//@ check-pass` means type checking and analysis must succeed without full code generation expectations.
- The compile flags are `-C opt-level=3`, which are part of the behavior under test.
