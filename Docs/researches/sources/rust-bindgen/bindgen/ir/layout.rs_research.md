# Research: sources/rust-bindgen/bindgen/ir/layout.rs

## Purpose
`layout.rs` models the physical size/alignment/packing information of an IR type and provides helpers for selecting integer backing types for opaque storage.

## Important APIs/data structures
- `Layout { size, align, packed }` stores byte size, byte alignment, and packing status.
- `Layout::known_type_for_size` maps common byte sizes to unsigned Rust integer `syn::Type`s.
- `Layout::new` creates a non-packed layout with explicit size and alignment.
- `Layout::for_size` chooses the maximum sensible alignment for a given size using the target pointer size from `BindgenContext`.

## Control flow
- Clang type layout extraction in other modules creates `Layout` values.
- For opaque or generated storage types, `for_size` computes alignment by increasing powers of two up to pointer size while the size remains divisible.
- `known_type_for_size` gives codegen a primitive integer representation when the size exactly matches 1, 2, 4, 8, or 16 bytes.

## Dependencies
The file depends on `BindgenContext` and `syn::parse_quote!`.

## Integration points
- `Type` and compound layout code store and query `Layout`.
- `context.rs` uses type layout before computing bitfield allocation units.
- Codegen uses known-size type mapping and layout values for opaque arrays, layout tests, and repr decisions.

## Risks
- `for_size` is heuristic and assumes power-of-two alignment up to pointer size; unusual target ABIs may need explicit Clang layout instead.
- `known_type_for_size` only covers integer sizes that have direct Rust primitives.
- `packed` defaults to false; callers must explicitly propagate packed layout data when relevant.

## Test/build signals
- The local `test_layout_for_size` checks pointer-size alignment behavior for one and three pointer-sized storage chunks.
- Generated layout tests are the broader signal that size and alignment decisions match Clang.
