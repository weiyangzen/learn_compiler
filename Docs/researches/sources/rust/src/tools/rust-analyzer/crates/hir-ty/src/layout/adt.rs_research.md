# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/layout/adt.rs

## Purpose
This file computes binary layouts for structs, unions, and enums. It gathers field layouts for every variant, applies representation attributes, handles unsafe-cell/unsafe-pinned niche restrictions for structs, and delegates the final packing/tagging decisions to `rustc_abi::LayoutCalculator`.

## Important APIs/data structures
- `layout_of_adt_query` is the ADT layout query for an `AdtId`, stored generic arguments, and stored parameter environment.
- `layout_of_adt_cycle_result` returns `LayoutError::RecursiveTypeWithoutIndirection` for salsa cycles.
- `repr_discr` chooses the integer size and signedness for enum discriminants based on `#[repr]`, target data layout, and min/max discriminant range.

## Control flow
The query loads the crate target data layout and creates a `LayoutCx`. A local `handle_variant` closure maps fields to their instantiated type layouts through `db.layout_of_ty`. Structs, unions, and enums then collect their variants, representation options, and special no-niche status. Unions call `layout_of_union`; structs and enums call `layout_of_struct_or_enum`, passing explicit discriminants from `db.const_eval_discriminant`, a discriminant representation chooser, and a final-field-sizedness flag for non-enums.

## Dependencies
The code uses `hir_def` ADT, variant, signature, and repr metadata; `rustc_abi::{Integer, ReprOptions, TargetDataLayout}`; `rustc_index::IndexVec`; `smallvec`; `triomphe::Arc`; and shared layout helpers/types from `layout.rs`.

## Integration points
`layout.rs` delegates `TyKind::Adt` to this query through `db.layout_of_adt`. The query calls back into `db.layout_of_ty` for field layouts, so recursive ADTs rely on salsa cycle detection and the cycle result. It also consumes const-evaluated enum discriminants and field type instantiation from the lowering layer.

## Risks
Recursive by-value types intentionally surface as layout errors. `repr_discr` treats high unsigned `u128` values as signed in a way the comment says should not affect layout except possibly debuginfo. User-specified repr integers that cannot fit discriminants return `UserReprTooSmall`. The final-field-sizedness flag is subtle for unsized structs and must remain aligned with rustc ABI expectations.

## Test/build signals
The parent layout test module covers structs, unions indirectly through constructors/types, enum discriminants, `repr(C)`, `repr(packed)`, generic fields, associated types, and recursion. Successful build also verifies compatibility with `rustc_abi::LayoutCalculator`'s ADT APIs.
