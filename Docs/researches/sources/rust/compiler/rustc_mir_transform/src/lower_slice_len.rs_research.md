# Research: sources/rust/compiler/rustc_mir_transform/src/lower_slice_len.rs

## Purpose
`lower_slice_len.rs` implements `LowerSliceLenCalls`, a small optimization pass that replaces calls to the slice length lang item with a `PtrMetadata` unary operation. It is intended to run before inlining so trivial slice length calls do not survive as normal calls.

## Important APIs/Data Structures
- `LowerSliceLenCalls` implements `crate::MirPass`; it is enabled when `mir_opt_level() > 0`.
- `lower_slice_len_call` rewrites one `BasicBlockData` terminator if it is a normal call to the slice length lang item.
- The replacement uses `Rvalue::UnaryOp(UnOp::PtrMetadata, arg)` assigned to the original destination.

## Control Flow
`run_pass` queries `tcx.lang_items().slice_len_fn()`. If the lang item is unavailable, the pass exits. Otherwise it iterates blocks with `as_mut_preserves_cfg` because each rewrite preserves the single successor. Matching calls must have one argument, a `func.const_fn_def()` equal to the slice length lang item, `CallSource::Normal`, and a normal target. The pass appends the metadata assignment and changes the terminator to `Goto` to the original target.

## Dependencies
- Lang item lookup through `TyCtxt::lang_items`.
- MIR call terminator, call source, statements, and unary operator types.
- `DefId` comparison with the lang item.

## Integration Points
- Declared in `lib.rs` as `mod lower_slice_len : LowerSliceLenCalls`.
- Runs early in `run_optimization_passes`, before inlining and before instsimplify.
- Produces the same `PtrMetadata` representation as intrinsic metadata lowering, making subsequent passes see a direct MIR operation.
- Preserves CFG shape, so no CFG invalidation is needed.

## Risks
- Only normal calls with an explicit target are rewritten; other call sources or diverging forms are ignored.
- The fast-rejection pattern assumes the slice len lang item and call shape are stable.
- Incorrectly rewriting non-slice-len functions would be serious, so the exact `DefId` comparison is the key guard.

## Test/Build Signals
- Optimized MIR at opt level 1+ should show `<[_]>::len` calls replaced by `PtrMetadata` and `Goto`.
- Opt level 0 should leave calls unchanged.
- Builds without the lang item should simply skip the pass.
- CFG-sensitive validation should see the same successor after rewriting.
