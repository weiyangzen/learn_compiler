# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/consts/valtree.rs

## Purpose

This file implements value constants and valtrees for the next solver. It converts evaluated allocation bytes into typed `ConstKind::Value` trees, interns valtree structures, and defines `ScalarInt`, the sized raw integer representation used for scalar leaves.

## Important APIs/Data Structures

- `ValueConst<'db>` pairs a type with an interned `ValTree`.
- `ValTreeKind<'db>` is the rustc-type-ir valtree kind specialized to `DbInterner`.
- `allocation_to_const` converts a typed byte allocation and `MemoryMap` into a solver `Const`.
- `ValTree<'db>` is an interned handle to `ValTreeInterned`.
- `ScalarInt` stores raw scalar bytes as `data: u128` plus a nonzero byte size.
- Conversion APIs include `try_from_uint`, `try_from_int`, truncating constructors, target-usize/isize helpers, bit extraction, bool/char conversion, integer conversions, and formatting traits.

## Control Flow

`allocation_to_const` first obtains target data layout. It then pattern matches on the type: scalar primitives become `ScalarInt` leaves; references to strings, slices, dynamic values, and sized referents are resolved through the memory map; tuples and arrays recursively convert field or element byte ranges into branch valtrees; unsupported or currently unimplemented types return the default error const.

`ValueConst::new` wraps a typed valtree. `ValTree::new` interns the valtree kind after lifetime transmutation; visiting and folding recurse into the inner kind and rebuild as needed.

`ScalarInt` constructors enforce size-aware truncation, while extraction methods either check the requested size or provide unchecked access. Signed conversions use target-size sign extension. Formatting avoids borrowing packed fields directly by forcing local copies.

## Dependencies

- Uses `MemoryMap`, MIR byte padding helpers, and const-eval helpers for array lengths.
- Depends on next-solver `Const`, `Ty`, `TyKind`, `Consts`, `DbInterner`, and `WorldExposer`.
- Uses layout queries through `TargetDataLayout` and `layout_of_ty`.
- Uses `rustc_abi::Size` for byte/bit sizing.
- Uses interned-storage macros and folding/visiting derive macros.

## Integration Points

- `Const::new_from_allocation` delegates concrete constant construction to `allocation_to_const`.
- Default `u8` constants from `next_solver.rs` are reused when building byte/string branches.
- MIR interpreter and const evaluation can expose concrete byte results to trait-solving const values through this conversion.
- Solver folding and visiting can traverse valtrees and their nested const branches.

## Risks

- Many type cases intentionally return error constants: ADTs, function items, closures, coroutines, unsafe binders, foreign types, patterns, unresolved aliases/params/infer values, and unsized ADT references.
- Byte slicing assumes layout offsets and sizes are valid; layout failures or memory-map misses degrade to error consts.
- Pointer/reference handling is simplified and has FIXME notes for unsized pointers and unsized ADTs.
- `ScalarInt` is packed; formatting and debug assertions must avoid creating unaligned references to fields.
- Host/target assumptions appear in `Ordering` conversion and target pointer-size helpers.

## Test/Build Signals

- Const-eval, MIR interpreter, string/byte-string, slice, array, tuple, bool, char, integer, and float constant tests exercise conversion paths.
- Invalid char or bool values should produce error consts or conversion errors rather than silently accepting invalid scalars.
- Formatting tests or debug output can validate `ScalarInt` hex/display behavior.
