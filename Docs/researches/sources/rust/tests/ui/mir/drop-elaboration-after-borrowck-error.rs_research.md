# Research: sources/rust/tests/ui/mir/drop-elaboration-after-borrowck-error.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Regression test for issue 81708 and issue 91816 where running a drop elaboration on a MIR which failed borrowck lead to an ICE.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `f`, `main`.
- Structs: `B`.
- Impl blocks under test: `impl B<T>`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The test reaches MIR building, optimization, or validation through a compact Rust program whose observable signal is compile success, expected diagnostics, or runtime behavior.

## Dependencies
- Standard/core library touchpoints include `String`.

## Integration Points
- Integrates with rustc MIR construction, optimization, validation, and codegen-facing regression coverage.

## Risks
- MIR optimization regressions can be silent unless the compiletest mode, panic pattern, or inline annotations continue to exercise the intended pass.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR destructor of`.
