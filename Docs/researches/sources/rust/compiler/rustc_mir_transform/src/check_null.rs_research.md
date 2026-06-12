# Research: sources/rust/compiler/rustc_mir_transform/src/check_null.rs

## Purpose
This UB-check pass inserts runtime assertions for null raw-pointer usages. It treats borrows as always requiring non-null pointers, while other raw-pointer uses only require non-null if the pointee is not zero-sized.

## Important APIs/data structures
`CheckNull` implements `crate::MirPass` and is enabled by `Session::ub_checks`. It delegates discovery and assertion insertion to `check_pointers`, with `insert_null_check` returning `PointerCheck`. The generated MIR uses `PtrToPtr`, `Transmute`, `LangItem::SizeOf`, boolean operations, and `AssertKind::NullPointerDereference`.

## Control flow
`run_pass` invokes `check_pointers` with no excluded pointees and without following field projections for borrows. For each selected pointer place, `insert_null_check` casts to a thin raw pointer, transmutes the address to `usize`, computes whether the pointee should be checked, compares the address to zero, combines the two booleans, negates the failure condition into an `is_ok` value, and returns the assertion kind.

## Dependencies
The pass depends on the shared local pointer-check framework, MIR construction APIs, `SizeOf` language item lookup, and UB-check session configuration.

## Integration points
It shares instrumentation placement with `CheckAlignment` through `check_pointers`. The `BorrowedFieldProjectionMode::NoFollowProjections` choice means the base raw pointer pointee type drives the zero-sized exception rather than a field projection's type.

## Risks
The ZST rule differs between borrows and non-borrow uses, so `PlaceContext` classification must remain accurate. Pointer address extraction uses MIR transmute to `usize`, which must remain valid for the compiler's runtime-check lowering assumptions. The pass skips entirely if the shared utility finds no panic implementation.

## Test/build signals
Tests should cover null raw-pointer reads/writes, shared and mutable borrows, zero-sized pointees, array pointees, field projections, and builds with UB checks disabled. MIR dumps should show the pointer address comparison and `NullPointerDereference` assert before the checked access.
