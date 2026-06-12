# Research: sources/rust/tests/ui/type/pattern_types/bad_pat.rs

## Purpose
This Rust UI test covers experimental pattern type checking. The local stress points are const generics or const contexts, type mismatch reporting, pattern type constraints. Top-level comments frame the case as: `FIXME: confusing diagnostic because not can be a binding`; `FIXME: reject with a type mismatch`.

## Important APIs/Data Structures
- Important declarations include `type NonNullU32_2` at line 6; `type Positive2` at line 8; `type Wild` at line 10; `type NonNull` at line 14; `type NonNull2` at line 18; `type Mismatch2` at line 22; `fn main` at line 24.
- Enabled unstable features include `pattern_types`, `pattern_type_macro`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
imports `std::pat::pattern_type`; feature gates `pattern_types`, `pattern_type_macro`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=6.
- Representative annotations: error at line 7 (` inclusive range with no end`); error at line 9 (` inclusive range with no end`); error at line 11 (` pattern not supported in pattern types`); error at line 15 (` expected one of `@` or `|`, found `null``); error at line 16 (` pattern not supported in pattern types`); error at line 19 (` expected `null`, found `nil``).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
