# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/layout.rs

## Purpose
This file computes binary layouts for non-ADT and top-level type forms, delegates ADTs to `layout/adt.rs`, and exposes layout query functions and shared layout index types. It translates `hir-ty` types into `rustc_abi::LayoutData` for size, alignment, scalar validity, pointer metadata, arrays, tuples, closures, coroutines, and special SIMD structs.

## Important APIs/data structures
- `layout_of_ty_query` is the main query for `StoredTy` plus `StoredParamEnvAndCrate`.
- `layout_of_ty_cycle_result` reports recursive types without indirection.
- `LayoutError` classifies layout failures such as placeholder types, error types, unevaluatable consts, invalid SIMD definitions, target layout absence, and recursion.
- `RustcFieldIdx` and `RustcEnumVariantIdx` adapt rust-analyzer field/variant indexing to `rustc_index::Idx`.
- `Layout`, `TagEncoding`, and `Variants` are aliases over `hir_def::layout` data using those indices.
- `layout_of_simd_ty`, `struct_tail_erasing_lifetimes`, `field_ty`, and `scalar_unit` are helper routines.

## Control flow
`layout_of_ty_query` fetches the target data layout for the crate, creates a post-analysis inference context, deeply normalizes the input type, and then matches on `TyKind`. ADTs are either delegated to `layout_of_adt` or handled as `#[repr(simd)]` structs. Scalars construct `Layout::scalar` with proper primitive and validity ranges. Tuples, arrays, slices, and strings are passed to `rustc_abi::LayoutCalculator`. References and raw pointers inspect the erased-lifetime tail to decide whether the pointer is thin or fat. Closures and coroutine-like types delegate to their tupled upvar type layout.

## Dependencies
The file depends on `rustc_abi` layout primitives and calculators, `hir_def` layout/attribute metadata, `la_arena` indices, `rustc_type_ir` primitive type enums, `consteval::try_const_usize`, `HirDatabase` layout queries, and next-solver type/interner APIs. It publicly re-exports ADT and target layout query functions from the submodules.

## Integration points
This is the type-level entry point used by `db.layout_of_ty`. It integrates with `db.target_data_layout`, `db.layout_of_adt`, `db.field_types`, const evaluation for array lengths, and trait environment normalization for aliases and associated types. The tests in `layout/tests.rs` and `layout/tests/closure.rs` call this path directly through test fixtures.

## Risks
Several type kinds are explicitly `NotImplemented`, including coroutine witnesses, pattern types, and unsafe binders. Placeholder, bound, infer, param, and alias leftovers fail with `HasPlaceholder`, so callers must normalize or monomorphize first. Pointer layout has FIXME notes around sized checks and associated-type normalization. SIMD validation is intentionally narrow: one array field with primitive scalar element layout.

## Test/build signals
The local `#[cfg(test)] mod tests` provides extensive size/alignment tests comparing computed layout with `std::mem` on the current machine target. Build signals also include use of `rustc_abi` APIs and target layout parsing through the sibling `target` module.
