# Research: sources/rust/tests/ui/lint/dead-code/tuple-struct-field.rs

## Purpose
Exercises the `dead_code` lint for a narrow item reachability pattern, ensuring rustc warns or stays silent for the constructs in this file. This source is a dead_code lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![deny(dead_code)]
- Lint knobs referenced: lint dead_code
- Declared Rust items include struct UnusedAtTheEnd, struct UnusedJustOneField, struct UnusedInTheMiddle, struct GoodUnit, struct GoodPhantom, struct Void, struct GoodVoid, type to, const LEN, fn main.

## Control Flow
- Compiletest first applies directives such as expected diagnostic: ^ NOTE: the lint level is defined here, expected diagnostic: ^ ERROR:fields `1`, `2`, `3`, and `4` are never read, expected diagnostic: | NOTE: fields in this struct, expected diagnostic: | HELP: consider removing these fields, expected diagnostic: ^ ERROR: field `0` is never read, expected diagnostic: | NOTE: field in this struct, expected diagnostic: | HELP: consider removing this field, expected diagnostic: ^ ERROR: fields `1`, `2`, and `4` are never read.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- use std::marker::PhantomData
- Depends on rustc lint passes and compiletest expected-output comparison.
- Uses standard library APIs or marker/types visible in the source.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Expected diagnostics include expected ^ NOTE: the lint level is defined here, expected ^ ERROR:fields `1`, `2`, `3`, and `4` are never read, expected | NOTE: fields in this struct, expected | HELP: consider removing these fields, expected ^ ERROR: field `0` is never read, expected | NOTE: field in this struct, expected | HELP: consider removing this field, expected ^ ERROR: fields `1`, `2`, and `4` are never read.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
