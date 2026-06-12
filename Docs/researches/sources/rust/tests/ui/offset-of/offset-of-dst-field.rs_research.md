# Research: sources/rust/tests/ui/offset-of/offset-of-dst-field.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`, `delta`, `generic_with_maybe_sized`, `illformed_tuple`.
- Structs: `Alpha`, `Beta`, `Gamma`, `Delta`.
- Traits: `Trait`.
- Type aliases: `Extern`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.

## Dependencies
- Imports include `std::marker::PointeeSized`, `std::mem::offset_of`.
- Unstable features enabled: `extern_types, sized_hierarchy`.
- Standard/core library touchpoints include `std::mem`, `std::marker`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR the size for values of type`.
