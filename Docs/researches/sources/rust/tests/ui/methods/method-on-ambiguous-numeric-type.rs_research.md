# Research: sources/rust/tests/ui/methods/method-on-ambiguous-numeric-type.rs

## Purpose
- This diagnostic UI test checks compiler suggestions for ambiguous or invalid method calls.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`, `qux`.
- Macros: `local_mac`, `local_mac_tt`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- Macro expansion is part of the control path, so diagnostic spans and backtraces are as important as the final semantic result.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Compiletest builds auxiliary crate(s): `macro-in-other-crate.rs`.
- External crates referenced in source: `macro_in_other_crate`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.
- The `aux-build` directive connects this test to a sibling auxiliary file that must be compiled with compatible crate metadata.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.
- The test likely depends on exact diagnostic spans or suggestion text, so wording-only compiler changes may require stderr updates without changing language behavior.

## Test/Build Signals
- Auxiliary crate dependencies are declared with `aux-build`: `macro-in-other-crate.rs`.
- Inline annotations expect diagnostics including `ERROR can't call method `neg` on ambiguous numeric type `{float}``, `ERROR can't call method `pow` on ambiguous numeric type `{integer}``.
