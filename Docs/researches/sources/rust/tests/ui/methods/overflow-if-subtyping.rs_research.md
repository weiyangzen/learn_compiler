# Research: sources/rust/tests/ui/methods/overflow-if-subtyping.rs

## Purpose
- This test stresses method probing so candidate search reports the intended error without infinite recursion or unnecessary work.
- Source comments emphasize: Regression test for #128887. Deleting this impl made it compile on beta Deleting the `: Mappable<T>` already made it error on stable.

## Important APIs/Data Structures
- Functions: `new`, `main`.
- Structs: `IndexWithIter`, `definition`.
- Traits: `Mappable`, `Bound`, `Generic`.
- Type aliases: `Output`.
- Impl blocks under test: `impl made it compile on beta impl<T> Bound<T> for T`, `impl IndexWithIter<I, M, T> where <M as Mappable<T>>::Output: Bound...`.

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

## Test/Build Signals
- `//@ check-pass` means type checking and analysis must succeed without full code generation expectations.
