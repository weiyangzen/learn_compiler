# Research: sources/rust/compiler/rustc_codegen_cranelift/src/codegen_i128.rs

## Purpose
This module handles selected 128-bit integer operations by emitting compiler-builtins calls where Cranelift cannot or should not directly lower the operation. It focuses on division, remainder, and checked multiplication overflow.

## Important APIs and Data Structures
- `maybe_codegen` returns a replacement `CValue` for `i128`/`u128` division and remainder, or `None` for operations handled elsewhere.
- `maybe_codegen_mul_checked` returns the pair `(result, overflow)` for checked 128-bit multiplication via runtime helpers.
- It uses `BinOp`, `CValue`, `CPlace`, `AbiParam`, `ArgumentPurpose`, and Cranelift `I128`.

## Control Flow
Each function first checks whether either operand is `i128` or `u128`; otherwise it returns `None`. Division and remainder select signed or unsigned helper names (`__divti3`, `__udivti3`, `__modti3`, `__umodti3`), load scalar operands, emit a libcall returning `I128`, and wrap it in the original layout. Checked multiplication allocates an `i32` overflow out-parameter stack slot, calls `__rust_i128_mulo` or `__rust_u128_mulo`, narrows the overflow flag to `i8`, and returns a scalar pair with tuple layout.

## Dependencies
The module depends on the common `FunctionCx::lib_call` path, type signedness from `type_sign`, integer cast helper `clif_intcast`, and compiler-builtins symbols declared in `compiler_builtins.rs`.

## Integration Points
Numeric lowering code can call these helpers before using native Cranelift instructions. `FunctionCx::lib_call` applies target-specific ABI adjustments, including Windows and s390x `i128` cases, so this module relies on ABI machinery for portability.

## Risks
The helper only covers a subset of 128-bit operations; callers must correctly fall back for add/sub/mul/shift/comparison operations. The checked multiply overflow out pointer must match the helper ABI. Wrong signedness selection will produce incorrect arithmetic.

## Test/Build Signals
Run tests for signed and unsigned 128-bit division/remainder and checked multiplication overflow. Linker failures for helper symbols, wrong arithmetic results, or tuple layout mismatch in checked operations are key signals.
