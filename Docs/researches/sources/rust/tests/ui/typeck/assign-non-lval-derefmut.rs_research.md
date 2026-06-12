# Research: sources/rust/tests/ui/typeck/assign-non-lval-derefmut.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery.

## Important APIs/Data Structures
- Important declarations include `fn main` at line 3.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
UI-test directives `@ run-rustfix`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ run-rustfix`.
- Inline diagnostic signal: error=4.
- Representative annotations: error at line 6 (`invalid left-hand side of assignment`); error at line 8 (`binary assignment operation `+=` cannot be applied to type `std::sync::MutexGuard<'_, usiz`); error at line 12 (`mismatched types`); error at line 14 (`binary assignment operation `+=` cannot be applied to type `std::sync::MutexGuard<'_, usiz`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
