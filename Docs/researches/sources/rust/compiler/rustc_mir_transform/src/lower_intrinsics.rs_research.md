# Research: sources/rust/compiler/rustc_mir_transform/src/lower_intrinsics.rs

## Purpose
`lower_intrinsics.rs` implements `LowerIntrinsics`, a required MIR pass that replaces selected intrinsic calls with direct MIR statements, rvalues, nondiverging intrinsics, gotos, or unreachable terminators.

## Important APIs/Data Structures
- `LowerIntrinsics` implements `crate::MirPass` and `is_required` returns `true`.
- The pass scans `TerminatorKind::Call` and recognizes `ty::FnDef` callees with `tcx.intrinsic`.
- `take_array` extracts expected intrinsic argument counts from the call argument slice.
- Lowered forms include `Rvalue::{Use, BinaryOp, Discriminant, Cast, RawPtr, Ref, Aggregate, UnaryOp}`, `StatementKind::Intrinsic`, and `TerminatorKind::{Goto, Unreachable}`.

## Control Flow
For each intrinsic call, the pass matches on the intrinsic symbol. Simple runtime-check and `forget` intrinsics assign constant/runtime-check operands and jump to the call target. Arithmetic intrinsics become `BinaryOp` assignments. `copy_nonoverlapping` and `assume` become `NonDivergingIntrinsic` statements. Pointer, metadata, discriminant, transmute, aggregate raw pointer, and unchecked slice access intrinsics become equivalent MIR rvalues.

Intrinsics that can have no normal target, such as `read_via_copy` or transmute to an uninhabited type, turn into `Unreachable` when appropriate. Unknown or unhandled intrinsic symbols are left as calls.

## Dependencies
- Intrinsic symbols from `rustc_span::sym` and intrinsic metadata from `TyCtxt::intrinsic`.
- MIR types and terminator/rvalue/statement definitions.
- Type inspection through `rustc_middle::ty`.
- `bug!` and `span_bug!` for invalid intrinsic shapes.
- `crate::take_array` from `lib.rs`.

## Integration Points
- Declared in `lib.rs` as `mod lower_intrinsics : LowerIntrinsics`.
- Runs in `run_runtime_cleanup_passes` before `RemovePlaceMention` and `SimplifyCfg::PreOptimizations`.
- Produces `NonDivergingIntrinsic::CopyNonOverlapping`, which other passes such as jump threading and MIR linting must understand.
- Handles intrinsics that MIR building intentionally leaves as calls until runtime MIR cleanup.

## Risks
- Each lowered intrinsic assumes exact argument counts and expected operand shapes; mismatches ICE via `bug!` or `span_bug!`.
- `read_via_copy` only supports passing a local and constructs a dereferenced place.
- `slice_get_unchecked` assumes local index places and non-indirect pointer-ish input.
- Lowering must preserve target/unreachable behavior for intrinsics with optional normal return targets.
- Newly added intrinsics require explicit lowering decisions or will remain as calls.

## Test/Build Signals
- MIR tests should show selected intrinsic calls lowered to assignments, intrinsic statements, gotos, or unreachable terminators.
- Build validation should catch wrong argument counts for compiler-generated intrinsic calls.
- CTFE/codegen tests should cover transmute lowering even for unreachable uninhabited destinations.
- Required-pass status means pass-injection or opt-level settings should not skip it.
