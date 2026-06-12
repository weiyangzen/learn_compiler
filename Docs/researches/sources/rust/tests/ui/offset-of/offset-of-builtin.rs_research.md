# Research: sources/rust/tests/ui/offset-of/offset-of-builtin.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: For the exposed macro we already test these errors in the other files, but this test helps to make sure the builtin construct also errors. This has the same examples as offset-of-arg-count.rs
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`, `t1`, `t2`, `t3`, `t4`, `t5`, `t6`, `t7`.
- Structs: `S`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- Unstable features enabled: `builtin_syntax`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR expected one of`, `ERROR expected expression`, `ERROR expected `)`, found `too``, `ERROR unexpected token`, `ERROR offset_of expects dot-separated field and variant names`.
