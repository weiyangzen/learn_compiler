# Research: sources/rust/tests/ui/offset-of/offset-of-tuple.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: We need to put these into curly braces, otherwise only one of the errors will be emitted and the others suppressed. All combinations of spaces (this sends different tokens to the parser)
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`, `nested`.
- Type aliases: `ComplexTup`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- Imports include `std::mem::offset_of`.
- Unstable features enabled: `builtin_syntax`.
- Standard/core library touchpoints include `std::mem`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR no rules expected`, `ERROR offset_of expects dot-separated field and variant names`, `ERROR unexpected token: `)``, `ERROR leading `+` is not supported`.
