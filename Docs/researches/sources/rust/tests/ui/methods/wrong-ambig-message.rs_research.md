# Research: sources/rust/tests/ui/methods/wrong-ambig-message.rs

## Purpose
- This diagnostic UI test checks compiler suggestions for ambiguous or invalid method calls.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`, `name`.
- Structs: `Container2`.
- Traits: `Hello`, `AName2`, `BName2`.
- Impl blocks under test: `impl AName2 for Container2`, `impl BName2 for Container2`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Standard/core library touchpoints include `String`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.
- The test likely depends on exact diagnostic spans or suggestion text, so wording-only compiler changes may require stderr updates without changing language behavior.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR : multiple applicable items in scope`.
