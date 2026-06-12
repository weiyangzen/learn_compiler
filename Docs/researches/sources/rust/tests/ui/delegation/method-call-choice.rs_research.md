# Research: sources/rust/tests/ui/delegation/method-call-choice.rs

## Purpose
This UI test is a regression target for experimental `fn_delegation` around `method-call-choice`. Its purpose
is to keep parser, lowering, resolution, and diagnostic paths from crashing while preserving the intended
compile-time diagnostics. Source comments add this intent: Make sure that the method call is not generated if
the path resolution does not have a `self` parameter.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 20: reuse to_reuse::foo { self.0 }
- declared items: trait Trait (line 3), fn foo (line 4), struct F (line 7), impl Trait for F (line 8), struct S (line 9), mod to_reuse (line 11), fn foo (line 14), impl Trait for S (line 17), fn main (line 24)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 1
diagnostic markers, with 1 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `fn_delegation`
- imports: `use crate::F`

## Integration Points
- Integrated as a rustc UI test in the `delegation regression` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 1 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 24 lines
