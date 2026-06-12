# Research: sources/rust/compiler/rustc_const_eval/src/interpret/operand.rs

## Purpose

`operand.rs` defines the interpreter representation for MIR operands and immediate values, plus the read-side helpers that evaluate operands, locals, constants, and places into typed operand values. It is optimized to avoid memory allocation for scalar, scalar-pair, uninitialized, and pointer-like values when possible.

The file is the read counterpart to `place.rs`: all high-level memory reads flow through operands or `Projectable` values, while writes flow through places.

## Important APIs/Data Structures

- `Immediate<Prov>` represents a self-contained value as `Scalar`, `ScalarPair`, or fully `Uninit`.
- `ImmTy<'tcx, Prov>` pairs an `Immediate` with `TyAndLayout`; it provides constructors for scalar, scalar pair, integers, booleans, ordering values, tuples, uninit, and layout-aware extraction.
- Private `Operand<Prov>` is either `Immediate` or `Indirect(MemPlace<Prov>)`.
- `OpTy<'tcx, Prov>` pairs an `Operand` with layout and provides conversion from `ImmTy` and `MPlaceTy`.
- `Projectable` implementations for `ImmTy` and `OpTy` allow field/index/downcast projection without always forcing memory.
- Read helpers include `read_immediate_raw`, `read_immediate`, `read_scalar`, `read_pointer`, `read_target_usize`, `read_target_isize`, `read_str`, `local_to_op`, `local_at_frame_to_op`, `place_to_op`, `eval_place_to_op`, `eval_operand`, and `const_val_to_op`.

## Control Flow

Immediate construction is layout-aware. Constructors assert or debug-check that scalar and scalar-pair values match the layout ABI. `Immediate::assert_matches_abi` validates sizes and provenance expectations against `BackendRepr`.

Projection on immediates uses `ImmTy::offset_`. It recognizes uninit values, uninhabited or zero-sized fields, whole-value projections, and scalar-pair field extraction. Anything outside the ABI assumptions is a compiler bug rather than interpreted UB.

Reading begins with `Projectable::to_op`. If the operand is indirect, `read_immediate_from_mplace_raw` may load it from memory when the layout has initialized scalar or scalar-pair ABI. Otherwise the operand stays indirect so large or memory-backed values are not copied unnecessarily. `read_immediate` is stricter: it requires scalar or scalar-pair ABI and rejects uninitialized bytes as UB.

Local reads go through `local_at_frame_to_op`, which computes or accepts a layout, reads the local state through the machine hook, asserts immediates are sized, and invokes `Machine::after_local_read`. Place reads use `place_to_op`; local projections can be represented by offsetting an `OpTy`, while memory places remain indirect.

MIR operand evaluation dispatches on `Copy`, `Move`, `RuntimeChecks`, and `Constant`. Constants are normalized in the current frame, then converted through `eval_mir_constant` or `const_val_to_op`. Constant allocations become immutable global-root memory places; scalar and slice constants become immediates when possible.

## Dependencies

- Depends on `place.rs` for `MPlaceTy`, `MemPlace`, `MemPlaceMeta`, and `PlaceTy`.
- Depends on `projection.rs` for `Projectable` and `OffsetMode`.
- Depends on `memory.rs` for `get_place_alloc`, global root pointer adjustment, and memory scalar reads.
- Depends on `stack.rs` for `Frame` and local-state access.
- Uses `rustc_abi::BackendRepr`, `TyAndLayout`, `mir::Operand`, `mir::ConstValue`, `ScalarInt`, and pretty-printing infrastructure.

## Integration Points

- `step.rs` uses `eval_operand`, `eval_place_to_op`, and scalar reads to evaluate rvalues, branches, call arguments, assertions, discriminants, and terminators.
- `operator.rs` consumes `ImmTy` values for unary and binary operations.
- `place.rs` calls `place_to_op` and immediate read helpers when copying, validating, dereferencing, or clearing provenance.
- `projection.rs` treats `OpTy` and `ImmTy` as `Projectable`, allowing a common projection pipeline for read and write paths.
- `Machine::after_local_read` lets machine implementations observe local reads without forcing locals into memory.

## Risks

- Scalar-pair layout handling is offset-sensitive. Loading or writing a scalar pair with the wrong source layout can preserve or destroy padding/provenance incorrectly.
- `Immediate::Uninit` can represent arbitrary sized data but only for sized layouts; unsized immediates are explicitly rejected.
- Some projection failures are `bug!`/`span_bug!`, meaning they indicate invalid compiler MIR or broken layout assumptions rather than user-code UB.
- `Move` currently does not invalidate the old location in `eval_operand`; semantics that need move tracking must account for this limitation elsewhere.
- Constant global pointers require `global_root_pointer` adjustment to match the machine provenance model; skipping it would mix CTFE provenance with machine provenance.

## Test/Build Signals

- Size assertions under 64-bit targets guard the memory footprint of `Immediate`, `ImmTy`, `Operand`, and `OpTy`.
- Interpreter tests should cover scalar, scalar-pair, uninit, ZST, wide pointer, slice/string, aggregate-field, and constant operand reads.
- UB tests should exercise uninitialized scalar reads, scalar size mismatches, invalid strings, and invalid pointer conversions.
- Debug builds provide strong signals through ABI assertions in immediate construction and projection.
