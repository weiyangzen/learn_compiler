# Research: sources/rust/tests/ui/delegation/recursive-delegation-pass.rs

## Purpose
This UI test exercises experimental `fn_delegation` behavior for `recursive-delegation-pass`. It validates
parser support, generated delegated calls, receiver/target expressions, macro interaction, recursion handling,
renaming, or unsupported syntax diagnostics depending on the constructs in the file.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 16: reuse crate::first_mod::to_reuse::foo { self + 1 }; line 17: reuse foo as bar { self + 1 }; line 18: reuse foo as bar1 { self + 1 }; line 19: reuse bar as goo { self + 1 }; line 20: reuse goo as koo { self + 1 }
- declared items: mod first_mod (line 8), mod to_reuse (line 9), fn foo (line 10), mod single_reuse (line 15), fn check (line 23), mod glob_reuse (line 33), fn check (line 37), mod second_mod (line 47), trait T (line 48), fn foo (line 49), trait TGlob (line 55), fn xd (line 56); 36 more declarations

## Control Flow
The UI harness compiles and runs the test. `main` drives the scenario, usually by constructing local values,
calling generated methods/functions, or checking assertions. Runtime assertions are part of the pass
condition. Important function entry points include `foo`, `check`, `check`, `foo`, `xd`, `foo1`, `foo2`,
`foo3`.

## Dependencies
- nightly feature gates: `fn_delegation`
- crate lint/config attrs: `allow(warnings)`

## Integration Points
- Integrated as a rustc UI test in the `delegation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- A false pass could hide regressions if the test stops exercising the intended construct while still compiling; keep the central declarations and calls live.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- directives: `//@ run-pass`; `//@ edition:2018`; `//@ aux-crate:recursive_delegation_aux=recursive-delegation-aux.rs`
- harness expectation: `run-pass`
- expected diagnostics: none inline in this source
- source size signal: 147 lines
