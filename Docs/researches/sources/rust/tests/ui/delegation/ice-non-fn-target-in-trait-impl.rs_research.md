# Research: sources/rust/tests/ui/delegation/ice-non-fn-target-in-trait-impl.rs

## Purpose
This UI test is a regression target for experimental `fn_delegation` around `ice-non-fn-target-in-trait-impl`.
Its purpose is to keep parser, lowering, resolution, and diagnostic paths from crashing while preserving the
intended compile-time diagnostics. Source comments add this intent: Regression test for #153743 and #153744.
Delegation to a module or crate root inside a trait impl should emit a resolution error, not ICE.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 13: reuse std::path::<> as bar;; line 15: reuse core::<> as bar2;
- declared items: trait Trait (line 7), fn bar (line 8), fn bar2 (line 9), impl Trait for () (line 12), fn main (line 19)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 2
diagnostic markers, with 2 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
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
- expected diagnostics: 2 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 19 lines
