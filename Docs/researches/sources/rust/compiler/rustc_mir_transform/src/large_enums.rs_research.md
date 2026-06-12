# Research: sources/rust/compiler/rustc_mir_transform/src/large_enums.rs

## Purpose
`large_enums.rs` implements `EnumSizeOpt`, an optional MIR optimization for large enums. It replaces full-size enum copies or moves with a runtime discriminant lookup and `copy_nonoverlapping` of only the active variant's size.

## Important APIs/Data Structures
- `EnumSizeOpt { discrepancy }` implements `crate::MirPass`; the discrepancy threshold controls how large the variant-size gap must be.
- `candidate` identifies suitable enum types and builds or reuses a constant allocation containing discriminant-indexed variant sizes.
- `MirPatch` inserts temporaries and replacement statements around the original assignment.
- The pass creates MIR for a size table, discriminant extraction, cast to `usize`, pointer casts to `*const/*mut u8`, and `NonDivergingIntrinsic::CopyNonOverlapping`.
- `FxHashMap<Ty<'tcx>, AllocId>` caches per-type lookup table allocations.

## Control Flow
The pass scans statements looking for `lhs = copy/move rhs`. If the destination type is a candidate enum, it inserts a constant `[usize; num_variants]` table, computes `discriminant(rhs)`, casts the discriminant to `usize`, loads the active variant size from the table, obtains raw byte pointers to `lhs` and `rhs`, emits `CopyNonOverlapping`, and nops the original assignment.

Candidate selection requires an enum with multiple non-niche variants, a maximum-minus-minimum variant size at least `discrepancy`, discriminants that fit into a dense `usize`-indexed table, and a computable layout. The lookup allocation is immutable after construction.

## Dependencies
- Layout data from `rustc_abi::{Variants, TagEncoding, Size}` and `tcx.layout_of`.
- Constant allocation construction through `interpret::Allocation`, `Scalar::from_target_usize`, and `reserve_and_set_memory_alloc`.
- MIR patching through `crate::patch::MirPatch`.
- Raw pointer and intrinsic MIR forms from `rustc_middle::mir`.

## Integration Points
- Declared in `lib.rs` as `mod large_enums : EnumSizeOpt`.
- Runs near the end of `run_optimization_passes` with `EnumSizeOpt { discrepancy: 128 }`, after destination propagation and local simplification.
- Gated by `sess.opts.unstable_opts.unsound_mir_opts` and MIR opt level 3+ because current platform-specific behavior is not considered sound.
- The emitted `CopyNonOverlapping` intrinsic is a MIR statement form that later codegen/runtime cleanup can handle.

## Risks
- The optimization is explicitly gated as unsound due to unresolved wasm and ARM behavior.
- Niche-encoded enums are rejected because discriminant-to-layout-size mapping is not straightforward.
- Sparse or huge discriminant spaces are rejected when discriminants do not fit a dense table.
- The transformation depends on target pointer size and alignment; generated MIR can differ by target while remaining intended to be valid.
- It assumes copying only the active variant bytes preserves semantics for accepted enum layouts.

## Test/Build Signals
- Only unstable opt-in builds with MIR opt level 3+ should exercise the pass.
- Tests should confirm no transformation for niche enums, single/empty variants, small discrepancy, and invalid discriminant ranges.
- MIR dumps should show the original enum move replaced by size-table load plus `CopyNonOverlapping`.
- Cross-target testing is important because the file notes target-alignment-dependent MIR and unresolved platform differences.
