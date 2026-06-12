# Research: sources/rust/tests/ui/delegation/recursive-delegation-ice-150152.rs

## Purpose
This UI test is a regression target for experimental `fn_delegation` around `recursive-delegation-ice-150152`.
Its purpose is to keep parser, lowering, resolution, and diagnostic paths from crashing while preserving the
intended compile-time diagnostics.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 11: reuse to_reuse::foo;; line 17: reuse to_reuse::foo;; line 25: reuse foo;
- declared items: mod first_example (line 3), mod to_reuse (line 4), struct S (line 5), impl Item for S<S> (line 8), mod second_example (line 15), trait Trait (line 16), mod to_reuse (line 20), fn foo (line 21), impl Trait for S (line 23), fn main (line 30)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 6
diagnostic markers, with 6 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `fn_delegation`

## Integration Points
- Integrated as a rustc UI test in the `delegation regression` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 6 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 30 lines
