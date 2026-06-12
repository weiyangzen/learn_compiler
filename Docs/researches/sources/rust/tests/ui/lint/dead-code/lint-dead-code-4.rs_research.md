# Research: sources/rust/tests/ui/lint/dead-code/lint-dead-code-4.rs

## Purpose
Exercises the `dead_code` lint for a narrow item reachability pattern, ensuring rustc warns or stays silent for the constructs in this file. This source is a dead_code lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![allow(unused_variables)], #![allow(non_camel_case_types)], #![deny(dead_code)]
- Lint knobs referenced: lint dead_code
- Declared Rust items include struct Foo, struct variants, struct Bar, struct Baz, enum XYZ, enum ABC, enum IJK, fn field_read, fn struct_variant_partial_use, fn field_match_in_patterns.

## Control Flow
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Expected diagnostics include expected ERROR: field `b` is never read, expected ERROR variants `X` and `Y` are never constructed, expected ERROR enum `ABC` is never used, expected ERROR variants `I` and `K` are never constructed, expected ERROR fields `b` and `c` are never read, expected ERROR: fields `x` and `c` are never read.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
