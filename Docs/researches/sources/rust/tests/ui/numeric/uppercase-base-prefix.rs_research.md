# Research: sources/rust/tests/ui/numeric/uppercase-base-prefix.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Checks that integers with an uppercase base prefix (0B, 0X, 0O) have a nice error
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- Compiletest directives present in the file define its harness mode: `//@ run-rustfix`.
- Inline annotations expect diagnostics including `ERROR invalid base prefix for number literal`, `NOTE base prefixes (`0xff`, `0b1010`, `0o755`) are lowercase`, `HELP try making the prefix lowercase`.
