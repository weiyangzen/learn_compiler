# Research: sources/rust/tests/ui/type-alias-impl-trait/incoherent-assoc-imp-trait.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are associated types. It is tied to regression issue(s) #67856. Top-level comments frame the case as: `Regression test for issue 67856`.

## Important APIs/Data Structures
- Important declarations include `trait MyTrait` at line 7; `impl MyTrait` at line 8; `impl` at line 10; `type Output` at line 12; `fn call_once` at line 13; `fn main` at line 15.
- Enabled unstable features include `unboxed_closures`, `impl_trait_in_assoc_type`, `fn_traits`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
feature gates `unboxed_closures`, `impl_trait_in_assoc_type`, `fn_traits`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- No explicit compiletest directives are present, so default UI-test behavior applies.
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 11 (`type parameter `F` must be used`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
