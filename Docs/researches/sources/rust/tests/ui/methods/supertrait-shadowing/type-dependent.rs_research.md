# Research: sources/rust/tests/ui/methods/supertrait-shadowing/type-dependent.rs

## Purpose
- This test exercises method and associated item lookup when subtraits, supertraits, feature gates, and scope rules can shadow inherited items.
- Source comments emphasize: Makes sure we can shadow with type-dependent method syntax.

## Important APIs/Data Structures
- Functions: `hello`, `foo`, `main`.
- Traits: `A`, `B`.
- Impl blocks under test: `impl A for T`, `impl B for T`.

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
- `//@ run-pass` means the test must compile and execute successfully.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
