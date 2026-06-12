# Research: sources/rust/tests/ui/lint/dead-code/unused-adt-impl-pub-trait-with-assoc-const.rs

## Purpose
Exercises the `dead_code` lint for a narrow item reachability pattern, ensuring rustc warns or stays silent for the constructs in this file. This source is a dead_code lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![deny(dead_code)]
- Lint knobs referenced: lint dead_code
- Declared Rust items include struct T1, struct T2, struct T3, trait Trait1, trait Trait2, trait Trait3, impl Trait1 for T1, impl Trait1 for T2, impl Trait2 for T1, impl Trait2 for T2.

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
- Expected diagnostics include expected ERROR struct `T1` is never constructed, expected ERROR field `0` is never read, expected ERROR struct `T3` is never constructed, expected ERROR trait `Trait1` is never used.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
