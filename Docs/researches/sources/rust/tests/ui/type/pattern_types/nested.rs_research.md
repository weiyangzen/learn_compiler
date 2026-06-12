# Research: sources/rust/tests/ui/type/pattern_types/nested.rs

## Purpose
This Rust UI test covers experimental pattern type checking. The local stress points are const generics or const contexts, pattern type constraints. Top-level comments frame the case as: `! Check that pattern types can only have specific base types`; `Undoing an inner pattern type's restrictions should either be forbidden,`; `or still validate correctly.`.

## Important APIs/Data Structures
- Important declarations include `const BAD_NESTING` at line 10; `const BAD_NESTING2` at line 15; `const BAD_NESTING3` at line 19; `const BAD_NESTING4` at line 24; `const BAD_NESTING5` at line 29; `fn main` at line 32.
- Enabled unstable features include `pattern_types`, `const_trait_impl`, `pattern_type_range_trait`, `pattern_type_macro`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
imports `std::pat::pattern_type`; feature gates `pattern_types`, `const_trait_impl`, `pattern_type_range_trait`, `pattern_type_macro`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=11.
- Representative annotations: error at line 11 (` not a valid base type for range patterns`); error at line 12 (` mismatched types`); error at line 16 (` not a valid base type for range patterns`); error at line 17 (` cannot apply unary operator `-` to type `(i32) is 1..``); error at line 20 (` not a valid base type for range patterns`); error at line 21 (` not a valid base type for range patterns`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
