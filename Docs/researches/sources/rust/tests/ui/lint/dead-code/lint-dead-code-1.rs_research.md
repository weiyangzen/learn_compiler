# Research: sources/rust/tests/ui/lint/dead-code/lint-dead-code-1.rs

## Purpose
Exercises the `dead_code` lint for a narrow item reachability pattern, ensuring rustc warns or stays silent for the constructs in this file. This source is a dead_code lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![no_std], #![allow(unused_variables)], #![allow(non_camel_case_types)], #![allow(non_upper_case_globals)], #![deny(dead_code)], #![crate_type="lib"]
- Lint knobs referenced: lint dead_code
- Declared Rust items include struct Bar, struct Bar2, struct PubStruct, struct PrivStruct, struct UsedStruct1, struct UsedStruct2, struct UsedStruct3, struct UsedStruct4, struct is, struct SemiUsedStruct.

## Control Flow
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Expected diagnostics include expected ERROR: struct `Bar` is never constructed, expected ERROR: static `priv_static` is never used, expected ERROR: constant `priv_const` is never used, expected ERROR: struct `PrivStruct` is never constructed, expected ERROR: enum `priv_enum` is never used, expected ERROR variant `bar3` is never constructed, expected ERROR: function `priv_fn` is never used, expected ERROR: function `foo` is never used.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
