# Research: sources/rust/tests/ui/delegation/hir-crate-items-before-lowering-ices.rs

## Purpose
This UI test is a regression target for experimental `fn_delegation` around `hir-crate-items-before-lowering-
ices`. Its purpose is to keep parser, lowering, resolution, and diagnostic paths from crashing while
preserving the intended compile-time diagnostics. Source comments add this intent: [ice_155127]~^ WARN: this
was previously accepted by the compiler but is being phased out; [ice_155164]~^ ERROR: complex const arguments
must be placed inside of a `const` block [ice_155202]~^ ERROR: cannot find value `async` in this scope

## Important APIs/Data Structures
- feature gates: `min_generic_const_args`, `fn_delegation`
- deprecated attributes: 2 occurrences
- delegation reuse sites: line 12: reuse foo; //[ice_155125]~ ERROR: the name `foo` is defined multiple times; line 28: reuse foo;; line 36: reuse a as b { //[ice_155128]~ ERROR: this function takes 0 arguments but 1 argument was supplied; line 50: reuse Iterator::fold;; line 64: reuse Trait::bar {
- declared items: mod ice_155125 (line 6), struct S (line 7), fn foo (line 11), mod ice_155127 (line 21), struct S (line 22), fn foo (line 24), impl S (line 25), mod ice_155128 (line 33), fn a (line 34), fn foo (line 37), mod ice_155164 (line 43), struct X (line 44); 7 more declarations

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `min_generic_const_args`, `fn_delegation`
- revision matrix: `//@ revisions: ice_155125 ice_155127 ice_155128 ice_155164 ice_155202`

## Integration Points
- Integrated as a rustc UI test in the `delegation regression` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- directives: `//@ revisions: ice_155125 ice_155127 ice_155128 ice_155164 ice_155202`
- harness expectation: `compile-fail`
- expected diagnostics: none inline in this source
- source size signal: 71 lines
