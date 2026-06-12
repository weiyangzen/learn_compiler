# Research: sources/rust/tests/ui/numeric/integer-literal-suffix-inference.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: the smallest positive values that need these types the smallest negative values that need these types the smallest values that need these types
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`, `id_i8`, `id_i16`, `id_i32`, `id_i64`, `id_isize`, `id_u8`, `id_u16`, `id_u32`, `id_u64`, `id_usize`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- Compiletest directives present in the file define its harness mode: `//@ dont-require-annotations: NOTE`.
- Inline annotations expect diagnostics including `ERROR mismatched types`, `NOTE expected `i8`, found `i16``, `NOTE expected `i8`, found `i32``, `NOTE expected `i8`, found `i64``, `NOTE expected `i8`, found `isize``, `NOTE expected `i16`, found `i8``.
