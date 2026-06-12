# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/primitive.rs

## Purpose
This small helper module re-exports primitive numeric type enums and maps rustc primitive integer/float kinds to their Rust source spelling.

## Important APIs/Data Structures
- Re-exports: `BuiltinFloat`, `BuiltinInt`, `BuiltinUint`, `FloatTy`, `IntTy`, and `UintTy`.
- `int_ty_to_string`, `uint_ty_to_string`, and `float_ty_to_string` return canonical primitive names.

## Control Flow
Each function is a direct match over its enum variants and returns a static string slice such as `i32`, `usize`, or `f64`.

## Dependencies
The file depends only on `hir_def::builtin_type` and `rustc_type_ir` primitive enums.

## Integration Points
The helpers support display, diagnostics, and any code path that needs stable primitive names without importing rustc or HIR enums directly.

## Risks
The main risk is enum drift: if rustc adds or renames primitive variants, these matches must be updated. Because the functions return fixed strings, localization or alternate display policies are intentionally outside this module.

## Test/Build Signals
There are no direct tests. Exhaustive matching makes build failures the primary signal when upstream primitive enums change, while display-oriented tests indirectly validate spellings.
