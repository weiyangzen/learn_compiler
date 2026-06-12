# Research: sources/rust/compiler/rustc_abi/src/layout.rs

## Purpose
`layout.rs` is the main layout calculator for arrays, SIMD vectors, structs, unions, enums, and coroutines. It computes `LayoutData` from field layouts, representation options, target data layout, and enum discriminant information.

## Important APIs/Data Structures
Important exported types include `FieldIdx`, `VariantIdx`, `LayoutCalculator`, and `LayoutCalculatorError`. Internally it uses `NicheBias`, `SimdVectorKind`, `LayoutData`, `VariantLayout`, `BackendRepr`, `FieldsShape`, `Variants`, `TagEncoding`, `Scalar`, `Niche`, `AbiAlign`, `ReprOptions`, and `StructKind`.

## Control Flow
`array_like` creates slice or fixed-array layouts. `simd_type` and `scalable_vector_type` delegate to `vector_type_layout`. `layout_of_struct_or_enum` filters absent variants, routes structs and optimizable univariant enums through `layout_of_struct`, and routes true multi-variant enums through `layout_of_enum`. Union layout scans the single variant's fields for max size/alignment and possible common ABI representation.

`layout_of_enum` first tries niche filling, then computes a direct tagged layout by selecting discriminant size/range, laying out prefixed variants, possibly widening the tag for alignment, and attempting scalar/scalar-pair ABI representations. It chooses niche filling when it is smaller or preserves a larger niche. `univariant_biased` performs field ordering, offset placement, niche selection, ABI optimization, size/alignment finalization, and unsized-tail validation.

## Dependencies
The file depends on `rustc_index`, `rustc_hashes`, `tracing`, and core ABI data types from the same crate. It delegates coroutine-specific logic to `layout/coroutine.rs`, simple constructors to `layout/simple.rs`, and nightly type wrappers to `layout/ty.rs`.

## Integration Points
This module is central to compiler type layout, codegen ABI classification, enum discriminant encoding, layout randomization, and rust-analyzer-facing diagnostics. Callers provide target data layout through `HasDataLayout` and field/variant layouts through indexed collections.

## Risks
Layout mistakes are high impact: they can cause ABI incompatibility, invalid enum discriminants, unsound niche use, overflow, or wrong offsets for unsized and packed/transparent types. The code contains delicate assumptions around absent uninhabited variants, 1-ZSTs, repr packing/alignment, randomization seeds, and scalar pair equivalence checks.

## Test/Build Signals
Build signals include compiling with feature combinations for `nightly` and `randomize`. Runtime validation is mainly through compiler layout, ABI, codegen, and UI tests. Internal error variants such as `SizeOverflow`, `ReprConflict`, and invalid SIMD errors provide diagnostic paths for bad inputs.
