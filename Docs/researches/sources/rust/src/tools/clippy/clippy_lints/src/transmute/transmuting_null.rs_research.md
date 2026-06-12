# Research: sources/rust/src/tools/clippy/clippy_lints/src/transmute/transmuting_null.rs

## Purpose
Detects transmuting a known null pointer value into a reference type, which would create an invalid reference.

## Important APIs/Data Structures
The API is `check(cx, expr, arg, to_ty) -> bool`. It uses `ConstEvalCtxt`, `Constant::RawPtr(0)`, expression pattern matching, and diagnostic item checks for pointer constructors.

## Control Flow
The function first requires the destination type to be a reference. It then recognizes null constants, `0 as *const _`, `std::ptr::null`, `without_provenance(_)(0)`, simple blocks, and const blocks, recursively peeling block wrappers before linting.

## Dependencies
Depends on `clippy_utils::consts`, integer-constant detection, diagnostic symbols for pointer APIs, and the parent `TRANSMUTING_NULL` lint declaration.

## Integration Points
Runs inside the transmute lint pipeline once the destination type and transmute argument are known.

## Risks
The logic is intentionally syntactic plus lightweight const evaluation. More complex null-producing expressions may not be caught, while recursion must stay limited to transparent block forms.

## Test/Build Signals
Test cases should include constants resolving to null, casts from zero, `ptr::null`, provenance constructors, braced and `const {}` wrappers, non-reference destinations, and nonzero pointer values.
