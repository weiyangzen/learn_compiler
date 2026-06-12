# Research: sources/rust/tests/ui/overloaded/overloaded-calls-nontuple.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`.
- Structs: `S`.
- Type aliases: `Output`.
- Impl blocks under test: `impl FnMut<isize> for S`, `impl FnOnce<isize> for S`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.

## Dependencies
- Imports include `std::ops::FnMut`.
- Unstable features enabled: `fn_traits, unboxed_closures`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR type parameter to bare `FnMut` trait must be a tuple`, `ERROR functions with the "rust-call" ABI must take a single non-self...`, `ERROR type parameter to bare `FnOnce` trait must be a tuple`, `ERROR `isize` is not a tuple`, `ERROR cannot use call notation`.
