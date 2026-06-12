# Research: sources/rust/tests/ui/lint/lint-attr-everywhere-early.rs

## Purpose
Exercises rustc lint behavior for `lint_attr_everywhere_early` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![allow(non_camel_case_types, unsafe_code, while_true, unused_parens)], #![deny(unsafe_code)], #![deny(unsafe_code)], #![deny(non_camel_case_types)], #![deny(unsafe_code)], #![deny(unsafe_code)]
- Lint knobs referenced: lint warnings
- Linkage/FFI attributes and extern surfaces: extern ABI C, extern ABI C, extern ABI C
- Declared Rust items include struct NON_CAMEL_IS_ALLOWED, struct ITEM_OUTER, struct Associated, struct StructFields, struct StructTuple, struct Match, struct TupleStruct, struct PatField, enum Enum, enum Enum.

## Control Flow
- Compiletest first applies directives such as edition:2015, expected diagnostic: ^ ERROR range patterns are deprecated, expected diagnostic: | WARNING this is accepted in the current edition, expected diagnostic: ^ ERROR range patterns are deprecated, expected diagnostic: | WARNING this is accepted in the current edition.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Expected diagnostics include expected ERROR type `type_outer` should have an upper camel case name, expected ERROR unnecessary parentheses around type, expected ERROR type `ITEM_OUTER` should have an upper camel case name, expected ERROR usage of an `unsafe` block, expected ERROR usage of an `unsafe` block, expected ERROR denote infinite loops with, expected ERROR denote infinite loops with, expected ERROR trait `trait_inner` should have an upper camel case name.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
