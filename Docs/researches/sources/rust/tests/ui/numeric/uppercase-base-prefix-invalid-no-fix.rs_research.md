# Research: sources/rust/tests/ui/numeric/uppercase-base-prefix-invalid-no-fix.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Checks that integers with seeming uppercase base prefixes do not get bogus capitalization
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
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR invalid suffix `X1a3` for number literal`, `NOTE invalid suffix `X1a3``, `HELP the suffix must be one of the numeric types (`u32`, `isize`, `...`, `ERROR invalid suffix `O123` for number literal`, `NOTE invalid suffix `O123``, `ERROR invalid suffix `B101` for number literal`.
