# Research: sources/rust/tests/ui/methods/probe-for-diagnostic-doesnt-do-extra-work.rs

## Purpose
- This test stresses method probing so candidate search reports the intended error without infinite recursion or unnecessary work.
- Source comments emphasize: Ensures that we don't spend an unnecessary amount of compiler time building suggestions for mistyped methods. This used to happen because when we had method lookup failures, we would do subsequent method lookups, and those would themselves
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`.
- Structs: `M0`, `M1`, `M2`, `M3`.
- Macros: `traits`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- Macro expansion is part of the control path, so diagnostic spans and backtraces are as important as the final semantic result.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR no method named `Au` found for struct `M0` in the current scope`.
