# Research: sources/rust/compiler/rustc_codegen_ssa/src/mir/intrinsic.rs

## Purpose

`intrinsic.rs` lowers Rust compiler intrinsics that can be implemented in generic SSA codegen. It handles memory intrinsics, volatile and non-temporal operations, arithmetic intrinsics, atomic operations, pointer metadata/offset intrinsics, caller location, validity checks, and fallback delegation for backend-specific intrinsics.

## Important APIs and data structures

- `copy_intrinsic` emits `memcpy` or `memmove` with optional volatile flags.
- `memset_intrinsic` emits `memset` with optional volatile flags.
- `FunctionCx::codegen_intrinsic_call` is the central dispatcher. It returns `Ok(())` when fully handled, or `Err(instance)` when the intrinsic should be called through a fallback implementation.
- `int_type_width_signed` and `float_type_width` validate intrinsic type arguments.
- Uses `AtomicRmwBinOp`, `SynchronizationScope`, `MemFlags`, `InvalidMonomorphization`, and `OperandRef`.

## Control flow

The dispatcher identifies the intrinsic by symbol name from the resolved instance. It first optimizes `typed_swap_nonoverlapping` when direct swapping is better or required. It validates nullary runtime intrinsics and sets up closures for common invalid-monomorphization diagnostics and atomic-order parsing.

The main match emits direct backend operations for handled intrinsics. Some intrinsics return immediately after side effects, such as `abort`, `caller_location`, memory copies, volatile stores, atomic stores, and fences. Others produce an `llval` that is stored into the provided result place at the end, with a special bool-store path. Unknown or backend-specific intrinsics are delegated to `bx.codegen_intrinsic_call`.

Atomic operations validate that type parameters are integer or pointer-compatible, parse const generic orderings, and call backend atomic load/store/rmw/cmpxchg/fence methods. Arithmetic paths validate integer or float operands before emitting exact division, fast/algebraic float ops, or unchecked float-to-int conversion.

## Dependencies

This file depends on `FunctionCx`, `OperandRef`, `PlaceRef`, target architecture checks, backend builder methods, `size_of_val` helpers for DST size/alignment, vtable helper `meth`, and diagnostic types in `crate::errors`.

## Integration points

- `block.rs` calls `codegen_intrinsic_call` from the intrinsic arm of call terminator lowering.
- Result storage is provided by call lowering as a `PlaceRef`, including temporary places for operand locals.
- Backend-specific intrinsics are left to `BuilderMethods::codegen_intrinsic_call`.
- Atomic and memory operations rely on backend memory flags and ordering support.

## Risks

- Intrinsic dispatch is symbol-name based; adding or renaming intrinsics requires keeping this table and fallback behavior aligned.
- Type validation is essential because invalid monomorphizations should emit diagnostics rather than generate malformed IR.
- Atomic pointer-vs-integer return handling uses `ret_ptr` flags and must match backend expectations.
- Some intrinsics are target-sensitive, such as SPIR-V swap behavior and architecture-specific backend intrinsics.

## Test/build signals

Relevant tests include intrinsic codegen tests for memory operations, volatile stores, exact division, float fast/algebraic ops, atomics and fences, pointer offset calculations, vtable size/alignment, `caller_location`, and invalid monomorphization diagnostics. Backend builds should also exercise fallback intrinsic handling.
