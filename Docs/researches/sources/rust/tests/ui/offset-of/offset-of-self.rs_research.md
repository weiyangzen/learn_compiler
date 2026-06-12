# Research: sources/rust/tests/ui/offset-of/offset-of-self.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `v_offs`, `v_offs_wrong_syntax`, `offs_in_c`, `offs_in_c_colon`, `off`, `v_offs_self`, `main`.
- Structs: `C`, `S`, `T`.
- Impl blocks under test: `impl S`, `impl super::n::T`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- Imports include `std::mem::offset_of`.
- Standard/core library touchpoints include `std::mem`.

## Integration Points


## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- The edition directive fixes parsing and lowering to edition `2015`.
- Inline annotations expect diagnostics including `ERROR offset_of expects dot-separated field and variant names`, `ERROR no field `Self` on type `S``, `ERROR cannot find type `S` in module`, `ERROR field `v` of struct `T` is private`, `ERROR cannot find type `Self` in this scope`, `ERROR no field `self` on type `S``.
