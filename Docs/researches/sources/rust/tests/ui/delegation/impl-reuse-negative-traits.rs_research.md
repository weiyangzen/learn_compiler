# Research: sources/rust/tests/ui/delegation/impl-reuse-negative-traits.rs

## Purpose
This UI test covers implementation reuse syntax in experimental `fn_delegation` for `impl-reuse-negative-
traits`. It focuses on copying trait impl members, rejecting invalid reuse sites, preserving hygiene, and
differentiating trait impls from inherent impls.

## Important APIs/Data Structures
- feature gates: `fn_delegation`, `negative_impls`
- delegation reuse sites: line 15: reuse impl !Trait for F { &self.0 }
- declared items: trait Trait (line 4), fn foo (line 5), struct S (line 8), impl Trait for S (line 9), fn foo (line 10), struct F (line 13), fn main (line 18)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 1
diagnostic markers, with 1 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `fn_delegation`, `negative_impls`

## Integration Points
- Integrated as a rustc UI test in the `delegation impl reuse` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 1 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 18 lines
