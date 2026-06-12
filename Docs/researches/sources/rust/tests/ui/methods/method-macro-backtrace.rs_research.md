# Research: sources/rust/tests/ui/methods/method-macro-backtrace.rs

## Purpose
- This UI test exercises Rust method lookup, receiver adjustment, and call resolution for a focused language edge case.
- Source comments emphasize: We had a bug where these wouldn't clean up macro backtrace frames. Cause an error. It shouldn't have any macro backtrace frames.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `bar`, `main`.
- Structs: `S`.
- Macros: `make_method`.
- Impl blocks under test: `impl S`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Macro expansion is part of the control path, so diagnostic spans and backtraces are as important as the final semantic result.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.

## Test/Build Signals
- Compiletest directives present in the file define its harness mode: `//@ forbid-output: in this expansion of`.
- Inline annotations expect diagnostics including `ERROR duplicate definitions`.
