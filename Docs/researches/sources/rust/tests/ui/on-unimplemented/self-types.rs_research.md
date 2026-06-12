# Research: sources/rust/tests/ui/on-unimplemented/self-types.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `needs_trait`, `main`.
- Structs: `Struct`.
- Enums: `Enum`.
- Traits: `Trait`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- Unstable features enabled: `rustc_attrs`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR union self type`, `ERROR enum self type`, `ERROR struct self type`.
