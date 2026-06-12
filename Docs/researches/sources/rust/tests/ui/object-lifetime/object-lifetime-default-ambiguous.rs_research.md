# Research: sources/rust/tests/ui/object-lifetime/object-lifetime-default-ambiguous.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Test that if a struct declares multiple region bounds for a given type parameter, an explicit lifetime bound is required on object lifetimes within.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `foo`, `a`, `b`, `c`, `d`, `e`, `f`, `main`.
- Structs: `Ref0`, `Ref1`, `Ref2`.
- Traits: `Test`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- No explicit compiletest directive appears in the file; it uses the default UI-test mode and inline annotations where present.
- Inline annotations expect diagnostics including `ERROR cannot deduce the lifetime bound for this trait object type`.
