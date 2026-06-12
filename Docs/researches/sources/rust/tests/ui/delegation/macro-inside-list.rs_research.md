# Research: sources/rust/tests/ui/delegation/macro-inside-list.rs

## Purpose
This UI test exercises experimental `fn_delegation` behavior for `macro-inside-list`. It validates parser
support, generated delegated calls, receiver/target expressions, macro interaction, recursion handling,
renaming, or unsupported syntax diagnostics depending on the constructs in the file. Source comments add this
intent: Macro expansion works inside delegation items.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 18: reuse <u8!() as Trait>::{foo, bar} { self_0!(self) }
- declared items: trait Trait (line 5), fn foo (line 6), fn bar (line 7), impl Trait for u8 (line 10), struct S (line 12), macro u8 (line 15), macro self_0 (line 16), impl Trait for S (line 17), fn main (line 21)

## Control Flow
The UI harness expects this source to check pass without running a binary. Compilation success proves that
parsing, expansion, lowering, resolution, and type checking accept the constructs in the file.

## Dependencies
- nightly feature gates: `fn_delegation`

## Integration Points
- Integrated as a rustc UI test in the `delegation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- directives: `//@ check-pass`
- harness expectation: `check-pass`
- expected diagnostics: none inline in this source
- source size signal: 25 lines
