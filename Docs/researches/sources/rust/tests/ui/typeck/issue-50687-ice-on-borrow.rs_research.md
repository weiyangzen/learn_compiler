# Research: sources/rust/tests/ui/typeck/issue-50687-ice-on-borrow.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. The local stress points are borrowing or adjustment behavior. It is tied to regression issue(s) #50687. Top-level comments frame the case as: `This previously caused an ICE at:`; `librustc/traits/structural_impls.rs:180: impossible case reached`.

## Important APIs/Data Structures
- Important declarations include `trait Constraint` at line 10; `struct Container` at line 12; `struct Borrowed` at line 16; `struct Owned` at line 17; `impl` at line 19; `fn write` at line 24; `fn flush` at line 28; `impl Borrow` at line 33; `fn borrow` at line 34; `fn func` at line 39.

## Control Flow
The file is organized around helper functions whose signatures or bodies instantiate the type-system case under test. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
imports `std::borrow::Borrow`, `std::io`, `std::io::Write`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 40 (`mismatched types`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
