# Research: sources/rust/compiler/rustc_const_eval/src/interpret/operator.rs

## Purpose

`operator.rs` implements MIR unary and binary operator evaluation for typed immediate values. It converts `ImmTy` operands into Rust primitive semantics for chars, bools, integers, floats, pointers, and pointer metadata.

The file keeps operator behavior independent from place storage. Inputs are already immediate, and outputs are returned as new `ImmTy` values with the appropriate result layout.

## Important APIs/Data Structures

- `InterpCx::binary_op` is the public entry point for `mir::BinOp`.
- `InterpCx::unary_op` is the public entry point for `mir::UnOp`.
- Internal helpers include `three_way_compare`, `binary_char_op`, `binary_bool_op`, `binary_float_op`, `binary_int_op`, `compute_size_in_bytes`, and `binary_ptr_op`.
- Result construction uses `ImmTy::from_bool`, `ImmTy::from_ordering`, `ImmTy::from_scalar`, `ImmTy::from_scalar_int`, `ImmTy::from_uint`, `ImmTy::from_int`, and `ImmTy::from_pair`.

## Control Flow

`binary_op` dispatches by the left operand's Rust type. Char and bool operations are direct comparisons or bitwise boolean operations. Float operations use `rustc_apfloat`, adjust NaN results through the interpreter context, and return either bool comparison results or float arithmetic results.

Integer operations first read both inputs as `ScalarInt` and branch on shifts, signed arithmetic, unsigned arithmetic, comparisons, overflow-reporting operators, and unchecked operators. Division by zero, remainder by zero, signed min divided or remmed by minus one, unchecked arithmetic overflow, and unchecked shift overflow become interpreter UB.

Pointer binary operations currently implement `Offset` directly. The evaluator reads the pointer, computes the pointee layout, multiplies element count by element size using `MulWithOverflow`, rejects overflow, converts to signed byte offset, and applies `ptr_offset_inbounds`. Other pointer operations are delegated to `Machine::binary_ptr_op` so machines such as Miri can define additional pointer semantics.

`unary_op` dispatches by type. Bool supports `Not`, floats support bitwise negation by sign flip, signed ints support `Not` and wrapping `Neg`, unsigned ints support `Not`, and raw/reference pointers support `PtrMetadata`, returning metadata for wide pointers or uninit unit for thin pointers.

## Dependencies

- Depends on `ImmTy`, `InterpCx`, `Machine`, `MemPlaceMeta`, and UB/result helpers from the interpreter module.
- Uses `rustc_middle::mir::{BinOp, UnOp}`, `TyAndLayout`, `Scalar`, `ScalarInt`, and `PointerArithmetic`.
- Uses `rustc_apfloat` for target-independent float arithmetic.
- Pointer offset behavior depends on layout queries and memory/provenance helpers implemented in other `InterpCx` modules.

## Integration Points

- `step.rs` calls `binary_op` for `Rvalue::BinaryOp` and `SwitchInt` equality comparisons, and `unary_op` for `Rvalue::UnaryOp`.
- `projection.rs` and `memory.rs` rely indirectly on `compute_size_in_bytes` for array/slice index size arithmetic.
- `Machine::binary_ptr_op` is the extension point for pointer comparisons or other pointer operations not handled generically here.
- Result layouts are checked by the caller in `step.rs` before writing the result into a destination place.

## Risks

- Shift operations intentionally implement MIR semantics rather than direct LLVM semantics; changing modulo/overflow handling can affect UB behavior.
- Unchecked operators must throw UB on overflow, while checked/overflowing operators must report overflow without throwing. Mixing these paths would be a serious semantic regression.
- Pointer `Offset` requires in-bounds arithmetic and correct signedness handling for `usize` operands that wrap into negative byte offsets.
- Float NaN adjustment is machine/context-sensitive; incorrect adjustment can make const evaluation nondeterminism or target behavior wrong.
- Pointer metadata for thin pointers returns uninitialized unit, which callers must tolerate as a ZST metadata value.

## Test/Build Signals

- Tests should cover all MIR integer operator families, especially unchecked overflow, division/remainder UB, signed min overflows, shift counts outside the bit width, and `Cmp`.
- Pointer tests should cover `Offset` with zero-sized and non-zero-sized pointees, positive/negative offsets, overflow, and out-of-bounds behavior.
- Float tests should exercise comparisons, arithmetic, remainder, negation, and NaN behavior.
- Type dispatch errors are `span_bug!`/`bug!`, so compiler tests that produce malformed MIR or layout mismatches should fail loudly in debug/development builds.
