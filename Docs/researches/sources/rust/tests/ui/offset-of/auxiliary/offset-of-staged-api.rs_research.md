# Research: sources/rust/tests/ui/offset-of/auxiliary/offset-of-staged-api.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.

## Important APIs/Data Structures
- Structs: `Unstable`, `Stable`, `StableWithUnstableField`, `StableWithUnstableFieldType`, `UnstableWithStableFieldType`.

## Control Flow
- The file is declarative; compiletest drives compilation and checks the resulting diagnostics or build mode.

## Dependencies
- Unstable features enabled: `staged_api`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
