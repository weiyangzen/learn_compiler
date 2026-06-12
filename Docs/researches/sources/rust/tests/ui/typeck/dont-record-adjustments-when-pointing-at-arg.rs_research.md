# Research: sources/rust/tests/ui/typeck/dont-record-adjustments-when-pointing-at-arg.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. The local stress points are closure typing, borrowing or adjustment behavior. Top-level comments frame the case as: `Don't record adjustments twice for *ns_window`.

## Important APIs/Data Structures
- Important declarations include `trait NSWindow` at line 1; `fn frame` at line 2; `fn setFrame_display_` at line 5; `impl NSWindow` at line 7; `struct NSRect` at line 9; `struct MainThreadSafe` at line 12; `impl` at line 13; `type Target` at line 14; `fn deref` at line 16; `fn main` at line 21.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
imports `std::ops::Deref`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 27 (`mismatched types`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
