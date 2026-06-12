# Research: sources/rust/compiler/rustc_mir_transform/src/check_alignment.rs

## Purpose
This UB-check pass inserts runtime assertions that raw-pointer dereferences and relevant borrows are aligned for their pointee type.

## Important APIs/data structures
`CheckAlignment` implements `crate::MirPass` and is enabled by `Session::ub_checks`. It delegates discovery and block splitting to `check_pointers`, returning a `PointerCheck` from `insert_alignment_check`. The inserted MIR uses `PtrToPtr`, `Transmute`, integer arithmetic, `LangItem::AlignOf`, `AssertKind::MisalignedPointerDereference`, and target `max_reliable_alignment`.

## Control flow
The pass excludes trivially aligned pointees (`bool`, `i8`, `u8`) and asks `check_pointers` to follow field projections for borrow checks. For each pointer use selected by the shared utility, `insert_alignment_check` casts the pointer to `*const ()`, transmutes it to `usize`, computes the alignment mask from `align_of::<T>() - 1`, optionally caps it by the target's reliable alignment, computes `addr & mask`, compares the result to zero, and returns an assertion payload.

## Dependencies
It depends on the local `check_pointers` utility, MIR construction APIs, language item lookup for `AlignOf`, target ABI alignment metadata, and UB-check session configuration.

## Integration points
The pass is one of the runtime UB instrumentation passes. Its `BorrowedFieldProjectionMode::FollowProjections` choice is important for expressions like `&(*ptr).field`, where the field type's alignment is the relevant contract rather than the base pointer's pointee type.

## Risks
The pointer-to-integer conversion is deliberately implemented through MIR casts; mistakes in cast kind or temporary type would break validation or produce wrong checks. Targets with unreliable high alignments require mask truncation, so target metadata affects correctness. The pass assumes the panic path inserted by `check_pointers` is nounwind.

## Test/build signals
Tests should cover raw pointer reads/writes, shared and mutable borrows of raw-pointer projections, packed or offset fields, excluded one-byte pointees, and targets with limited reliable alignment. MIR dumps should show the inserted address/mask computation before the checked access.
