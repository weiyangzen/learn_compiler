# Research: sources/rust/tests/ui/methods/tuple-suggestions-issue-142488.rs

## Purpose
- This diagnostic UI test checks compiler suggestions for ambiguous or invalid method calls.
- Source comments emphasize: Regression test for issue #142488, a diagnostics ICE when trying to suggest missing methods present in similar tuple types. This is a few of the MCVEs from the issues and its many duplicates.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`, `meth`, `mcve2`, `f`, `mcve3`.
- Structs: `Struct`.
- Traits: `Trait`, `I`, `Tr`.
- Impl blocks under test: `impl Trait for (T, U)`, `impl I for Struct`, `impl Tr for T where T: I`.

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
- The test likely depends on exact diagnostic spans or suggestion text, so wording-only compiler changes may require stderr updates without changing language behavior.
- As a regression test, its narrow shape may encode a historical compiler bug rather than broad language coverage.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR : cannot find value `x` in this scope`, `ERROR : the method `to_string` exists for tuple`, `ERROR : the method `meth` exists for tuple`, `ERROR : the method `f` exists for tuple`.
