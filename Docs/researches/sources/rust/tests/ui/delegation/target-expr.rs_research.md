# Research: sources/rust/tests/ui/delegation/target-expr.rs

## Purpose
This UI test exercises experimental `fn_delegation` behavior for `target-expr`. It validates parser support,
generated delegated calls, receiver/target expressions, macro interaction, recursion handling, renaming, or
unsupported syntax diagnostics depending on the constructs in the file.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 17: reuse Trait::static_method {; line 27: reuse <S as Trait>::static_method {
- declared items: trait Trait (line 5), fn static_method (line 6), struct F (line 9), struct S (line 11), impl Trait for S (line 12), fn foo (line 14), fn bar (line 16), fn main (line 25)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 6
diagnostic markers, with 6 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `fn_delegation`
- compile flags: `//@ compile-flags: -Z deduplicate-diagnostics=yes`

## Integration Points
- Integrated as a rustc UI test in the `delegation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- directives: `//@ compile-flags: -Z deduplicate-diagnostics=yes`
- harness expectation: `compile-fail`
- expected diagnostics: 6 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 39 lines
