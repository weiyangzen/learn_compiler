# Research: sources/rust/tests/ui/delegation/generics/trait-impl-wrong-args-count.rs

## Purpose
This UI test covers generic handling in experimental `fn_delegation` for `trait-impl-wrong-args-count`. The
file stresses name resolution, synthetic parameters, lifetime ribs, trait method delegation, or regression
behavior around generic substitutions. Source comments add this intent: Testing delegation from trait impl to
free functions. Testing delegations of trait impl to other different trait with errors in Trait1 generics
count. Testing delegations of trait impl to other different trait with Trait1::bar and Trait1::foo wrong
generics count.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 24: reuse to_reuse::bar;; line 27: reuse to_reuse::bar1;; line 30: reuse to_reuse::bar2;; line 34: reuse to_reuse::bar2::<i32, i32, i32, i32, i32, i32, 123, true> as bar3;; line 36: reuse to_reuse::bar2::<i32, i32, i32, i32, i32, i32, 123, true> as bar4;
- declared items: mod test_1 (line 4), mod to_reuse (line 5), fn bar (line 6), fn bar1 (line 7), fn bar2 (line 8), trait Trait (line 11), fn bar (line 12), fn bar1 (line 13), fn bar2 (line 14), fn bar3 (line 15), fn bar4 (line 16), struct X (line 19); 27 more declarations

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 11
diagnostic markers, with 11 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `fn_delegation`

## Integration Points
- Integrated as a rustc UI test in the `delegation generics` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 11 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 110 lines
