# Research: sources/rust/tests/ui/methods/method-call-lifetime-args-lint-fail.rs

## Purpose
- This test pins method-call handling for explicit lifetime and type arguments, especially early-bound versus late-bound lifetime behavior.
- Source comments emphasize: 'late lifetimes here belong to nested types not to the tested functions. Make sure `u8` is substituted and not replaced with an inference variable
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `late`, `late_implicit`, `late_early`, `late_implicit_early`, `early_tricky_explicit`, `early_tricky_implicit`, `method_call`, `ufcs`, `lint_not_inference_error`, `f`, `main`.
- Structs: `S`.
- Impl blocks under test: `impl S`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Standard/core library touchpoints include `Box`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.
- Early-bound and late-bound lifetime classification is fragile because the same syntax is accepted in some UFCS or method-call positions and rejected in others.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR cannot specify lifetime arguments explicitly`, `WARN this was previously accepted`.
