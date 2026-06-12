# Research: sources/rust/src/tools/clippy/clippy_lints/src/volatile_composites.rs

## Purpose
This file implements `VOLATILE_COMPOSITES`, a nursery lint that warns when volatile reads or writes operate on types whose load/store behavior may be composite or implementation-defined.

## Important APIs/Data Structures
- Type predicates include `is_zero_sized_ty`, `is_narrow_ptr`, `is_enum_repr_c`, `is_struct_repr_transparent`, `is_simd_repr`, and `is_volatile_safe_ty`.
- `report_volatile_safe` emits diagnostics for non-safe pointee types.
- `VolatileComposites` is a late lint pass over expressions.

## Control Flow
`check_expr` recognizes method calls named `read_volatile`/`write_volatile` on raw pointers or `NonNull`, and function calls to `std::ptr::{read,write}_volatile`. It extracts the pointee type and reports if `is_volatile_safe_ty` rejects it. Safe types include primitives, thin pointers/references, zero-sized types, payload-free repr enums, SIMD with safe element types, repr-transparent structs with one non-zero-sized safe field, and generic/unknown types.

## Dependencies
The lint uses Clippy diagnostics, type diagnostic symbols, path resolution, rustc HIR expressions, rustc layout computation, ADT representation metadata, SIMD helpers, and type visitation.

## Integration Points
It integrates with rustc type layout and representation data to decide whether volatile access is likely a single primitive-like operation. It covers both inherent pointer methods and free functions.

## Risks
The definition of volatile-safe is policy-heavy and may need updates for new reprs, pointer types, or platform-specific behavior. Generics are allowed to avoid noise, creating intentional false negatives.

## Test/Build Signals
Tests should cover primitives, structs, repr-transparent wrappers, zero-sized fields, payload-free repr enums, SIMD wrappers, raw pointers, `NonNull`, free functions, and generic types. Build signals include layout/representation API changes or new volatile API shapes.
