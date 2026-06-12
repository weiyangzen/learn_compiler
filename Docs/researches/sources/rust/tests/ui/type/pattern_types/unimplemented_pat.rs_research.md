# Research: sources/rust/tests/ui/type/pattern_types/unimplemented_pat.rs

## Purpose
This Rust UI test covers experimental pattern type checking. The local stress points are pattern type constraints. Top-level comments frame the case as: `! This test ensures we do not ICE for unimplemented`; `! patterns even if the feature gate is enabled.`.

## Important APIs/Data Structures
- Important declarations include `type Always` at line 8; `type Binding` at line 11; `fn main` at line 14.
- Enabled unstable features include `pattern_type_macro`, `pattern_types`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
imports `std::pat::pattern_type`; feature gates `pattern_type_macro`, `pattern_types`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=2.
- Representative annotations: error at line 9 (` pattern not supported`); error at line 12 (` pattern not supported`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
