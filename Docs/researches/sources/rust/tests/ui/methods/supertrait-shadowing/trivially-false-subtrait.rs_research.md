# Research: sources/rust/tests/ui/methods/supertrait-shadowing/trivially-false-subtrait.rs

## Purpose
- This test exercises method and associated item lookup when subtraits, supertraits, feature gates, and scope rules can shadow inherited items.
- Source comments emphasize: Make sure we don't prefer a subtrait that we would've otherwise eliminated in `consider_probe` during method probing.

## Important APIs/Data Structures
- Functions: `hello`, `main`.
- Structs: `W`.
- Traits: `Upstream`, `Downstream`, `Foo`.
- Impl blocks under test: `impl Upstream for T`, `impl Downstream for W<T> where T: Foo`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.
- Feature-gated supertrait item shadowing can change visible candidates across revisions, making scope and stability conditions part of the expected result.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
