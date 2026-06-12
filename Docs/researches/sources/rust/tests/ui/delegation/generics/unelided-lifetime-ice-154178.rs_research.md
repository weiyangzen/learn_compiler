# Research: sources/rust/tests/ui/delegation/generics/unelided-lifetime-ice-154178.rs

## Purpose
This UI test covers generic handling in experimental `fn_delegation` for `unelided-lifetime-ice-154178`. The
file stresses name resolution, synthetic parameters, lifetime ribs, trait method delegation, or regression
behavior around generic substitutions.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 8: reuse foo::<1>;
- declared items: fn foo (line 5), trait Trait (line 7), fn main (line 12)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 1
diagnostic markers, with 1 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `fn_delegation`
- compile flags: `//@ compile-flags: -Z deduplicate-diagnostics=yes`

## Integration Points
- Integrated as a rustc UI test in the `delegation generics` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- directives: `//@ compile-flags: -Z deduplicate-diagnostics=yes`
- harness expectation: `compile-fail`
- expected diagnostics: 1 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 12 lines
