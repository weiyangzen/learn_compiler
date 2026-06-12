# Research: sources/rust/tests/ui/delegation/impl-reuse-illegal-places.rs

## Purpose
This UI test covers implementation reuse syntax in experimental `fn_delegation` for `impl-reuse-illegal-
places`. It focuses on copying trait impl members, rejecting invalid reuse sites, preserving hygiene, and
differentiating trait impls from inherent impls.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 13: reuse impl T for F { self.0 }; line 18: reuse impl T for F { self.0 }; line 23: reuse impl T for F { self.0 }; line 28: reuse impl T for F { self.0 }; line 37: reuse inner::{
- declared items: trait T (line 3), fn f (line 4), struct S (line 7), impl T for S (line 8), struct F (line 10), struct X (line 12), impl X (line 17), trait Trait (line 22), mod m (line 32), mod inner (line 33), fn foo (line 34), fn main (line 50)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 12
diagnostic markers, with 12 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `fn_delegation`

## Integration Points
- Integrated as a rustc UI test in the `delegation impl reuse` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 12 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 50 lines
