# Research: sources/rust/tests/ui/methods/supertrait-shadowing/unstable.rs

## Purpose
- This test exercises method and associated item lookup when subtraits, supertraits, feature gates, and scope rules can shadow inherited items.
- Source comments emphasize: This tests the interaction of feature staging and supertrait item shadowing. When a feature is *off*, then we should not consider unstable methods for probing. When a feature is *on*, then we follow the normal supertrait item shadowing rules:
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Compiletest builds auxiliary crate(s): `shadowed_stability.rs`.
- External crates referenced in source: `shadowed_stability`.
- Imports include `shadowed_stability::*`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.
- The `aux-build` directive connects this test to a sibling auxiliary file that must be compiled with compatible crate metadata.
- Revision and `cfg` handling make this one source contribute multiple expected outcomes to compiletest.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.
- Feature-gated supertrait item shadowing can change visible candidates across revisions, making scope and stability conditions part of the expected result.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Failure-mode directives require the listed diagnostics or failure status rather than a successful build.
- Revision directives run the same source under these configurations: `off_normal on_normal off_shadowing on_shadowing`.
- Auxiliary crate dependencies are declared with `aux-build`: `shadowed_stability.rs`.
- Inline annotations expect diagnostics including `WARN a method with this name may be added`, `WARN once this associated item is added`, `ERROR multiple applicable items in scope`.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
