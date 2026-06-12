# Research: sources/rust/tests/ui/delegation/impl-reuse-pass.rs

## Purpose
This UI test covers implementation reuse syntax in experimental `fn_delegation` for `impl-reuse-pass`. It
focuses on copying trait impl members, rejecting invalid reuse sites, preserving hygiene, and differentiating
trait impls from inherent impls.

## Important APIs/Data Structures
- feature gates: `fn_delegation`, `const_trait_impl`
- delegation reuse sites: line 18: reuse impl T for F { self.0 }; line 38: reuse impl SecondTrait for dyn T { self.foo().as_ref() }; line 56: reuse impl first::second::T for F { self.0 }; line 75: reuse impl T for F;; line 96: reuse unsafe impl UnsafeTrait for F { self.0 }
- declared items: mod default (line 7), trait T (line 8), fn foo (line 9), fn bar (line 10), fn goo (line 11), struct S (line 14), impl T for S (line 15), struct F (line 17), fn f (line 20), mod dyn_traits (line 29), trait T (line 30), fn foo (line 31); 83 more declarations

## Control Flow
The UI harness expects this source to check pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- nightly feature gates: `fn_delegation`, `const_trait_impl`
- imports: `use complex_path::first::second::T`
- crate lint/config attrs: `allow(warnings)`

## Integration Points
- Integrated as a rustc UI test in the `delegation impl reuse` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- directives: `//@ check-pass`
- harness expectation: `check-pass`
- expected diagnostics: none inline in this source
- source size signal: 266 lines
