# Research: sources/rust/tests/ui/methods/supertrait-shadowing/false-subtrait-after-inference.rs

## Purpose
- This test exercises method and associated item lookup when subtraits, supertraits, feature gates, and scope rules can shadow inherited items.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `hello`, `main`.
- Structs: `W`.
- Traits: `Upstream`, `Downstream`, `item`, `Foo`, `bound`.
- Impl blocks under test: `impl Upstream for T`, `impl Downstream for W<T> where T: Foo`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Unstable features enabled: `supertrait_item_shadowing`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.
- Feature-gated supertrait item shadowing can change visible candidates across revisions, making scope and stability conditions part of the expected result.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `WARN trait item `hello` from `Downstream` shadows identically named...`, `ERROR the trait bound `i32: Foo` is not satisfied`.
