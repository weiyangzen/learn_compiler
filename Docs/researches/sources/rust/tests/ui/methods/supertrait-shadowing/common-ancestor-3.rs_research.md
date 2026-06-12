# Research: sources/rust/tests/ui/methods/supertrait-shadowing/common-ancestor-3.rs

## Purpose
- This test exercises method and associated item lookup when subtraits, supertraits, feature gates, and scope rules can shadow inherited items.
- Source comments emphasize: `D` extends `C` which extends `B` and `A`
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `hello`, `main`.
- Traits: `A`, `B`, `C`, `item`, `D`.
- Impl blocks under test: `impl A for T`, `impl B for T`, `impl C for T`, `impl D for T`.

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
- Inline annotations expect diagnostics including `WARN trait item `hello` from `C` shadows identically named item`, `WARN trait item `hello` from `D` shadows identically named item`, `WARN trait item `hello` from `D` shadows identically named item fro...`.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
