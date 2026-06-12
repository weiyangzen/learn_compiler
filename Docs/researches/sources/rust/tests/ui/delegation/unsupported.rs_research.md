# Research: sources/rust/tests/ui/delegation/unsupported.rs

## Purpose
This UI test exercises experimental `fn_delegation` behavior for `unsupported`. It validates parser support,
generated delegated calls, receiver/target expressions, macro interaction, recursion handling, renaming, or
unsupported syntax diagnostics depending on the constructs in the file. Source comments add this intent: Next
solver revision included because of trait-system-refactor-initiative#234. If we end up in a query cycle, it
should be okay as long as results are the same. FIXME: Inherited `impl Trait`s create query cycles when used
inside trait impls.

## Important APIs/Data Structures
- feature gates: `const_trait_impl`, `c_variadic`, `fn_delegation`
- delegation reuse sites: line 30: reuse to_reuse::opaque_ret;; line 33: reuse ToReuse::opaque_ret;; line 43: pub reuse to_reuse2::foo;; line 46: reuse to_reuse1::foo;; line 54: reuse Trait::foo;
- declared items: mod opaque (line 14), trait Trait (line 15), impl Trait for () (line 16), mod to_reuse (line 18), fn opaque_ret (line 21), trait ToReuse (line 24), fn opaque_ret (line 25), impl ToReuse for u8 (line 29), impl ToReuse for u16 (line 32), mod recursive (line 37), mod to_reuse1 (line 38), mod to_reuse2 (line 39); 5 more declarations

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 3
diagnostic markers, with 3 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `const_trait_impl`, `c_variadic`, `fn_delegation`
- imports: `use super::Trait`
- compile flags: `//@ compile-flags: -Z deduplicate-diagnostics=yes`, `//@[next] compile-flags: -Znext-solver`
- revision matrix: `//@ revisions: current next`

## Integration Points
- Integrated as a rustc UI test in the `delegation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- directives: `//@ compile-flags: -Z deduplicate-diagnostics=yes`; `//@ revisions: current next`; `//@ ignore-compare-mode-next-solver (explicit revisions)`; `//@[next] compile-flags: -Znext-solver`; `//@ check-fail`; `//@ ignore-parallel-frontend query cycle`
- harness expectation: `compile-fail`
- expected diagnostics: 3 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 58 lines
