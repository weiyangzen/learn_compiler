# Research: sources/rust/compiler/rustc_const_eval/src/interpret/traits.rs

## Purpose

`traits.rs` implements interpreter support for trait-object vtables and dyn-object unpacking. It lets const-eval and Miri build symbolic vtable allocations, recover size/alignment and concrete erased self types from vtables, and verify that wide-pointer metadata matches the expected dyn-trait predicate set.

## Important APIs/Data Structures

- `InterpCx::get_vtable_ptr` erases regions, rejects still-generic inputs with `ensure_monomorphic_enough`, reserves a vtable allocation through `TyCtxt`, and returns a rooted interpreter pointer.
- `InterpCx::get_vtable_size_and_align` asks the vtable for its erased concrete type, lays it out, and returns `(Size, Align)`.
- `InterpCx::vtable_entries` instantiates the principal trait ref for a dyn type or falls back to `TyCtxt::COMMON_VTABLE_ENTRIES`.
- `InterpCx::check_vtable_for_type` compares non-auto existential predicates after stable sorting and normalization.
- `InterpCx::unpack_dyn_trait` converts a `dyn Trait` memory place into the concrete sized layout named by its vtable.

## Control Flow

`get_vtable_ptr` normalizes the type inputs first, then delegates allocation identity to the global allocation table. `check_vtable_for_type` drops auto traits, sorts/deduplicates predicates, checks arity, normalizes late-bound regions, and throws `InvalidVTableTrait` on mismatch. `unpack_dyn_trait` reads wide metadata as a vtable pointer, validates it against the expected predicates, loads the concrete type layout, and reinterprets the same address with no metadata.

## Dependencies

The file depends on interpreter pointer/place primitives from `interpret`, vtable allocation and trait-predicate comparison APIs from `rustc_middle::ty`, `rustc_abi` layout sizes/alignments, and `ensure_monomorphic_enough` from the sibling interpreter utility module.

## Integration Points

It is consumed by value traversal and validity checking for `dyn Trait` values, by casts/coercions that need vtables, and by any interpreter operation that needs object size/alignment from metadata.

## Risks

The trait check intentionally ignores auto traits, so it must stay aligned with the compiler's current dyn-object validity model. Region erasure and normalization mean subtle higher-ranked predicate cases are accepted only when normalized predicates compare equal. `unpack_dyn_trait` is effectively a transmute of the place layout, so incorrect vtable typing would corrupt later traversal.

## Test/Build Signals

Build coverage comes from `rustc_const_eval` compiling against current `TyCtxt` vtable APIs. Runtime signals are UI/Miri tests involving dyn trait constants, invalid vtable metadata, trait upcasts, and validation of `dyn Trait` references.
