# Research: sources/rust/compiler/rustc_codegen_cranelift/src/intrinsics/mod.rs

## Purpose

This file is the main intrinsic lowering module for the Cranelift backend. It handles Rust compiler intrinsics, dispatches SIMD and LLVM intrinsic families, lowers many operations directly to Cranelift IR or libc/compiler-builtins calls, and falls back to intrinsic bodies when allowed.

## Important APIs/Data Structures

- `intrinsic_args!`: validates argument count and codegens MIR operands.
- Submodules: `llvm`, `llvm_aarch64`, `llvm_x86`, and `simd`.
- Re-export: `codegen_llvm_intrinsic_call`.
- `clif_vector_type`: maps SIMD layouts to Cranelift vector types.
- SIMD lane helpers: `simd_for_each_lane`, `simd_pair_for_each_lane_typed`, `simd_pair_for_each_lane`, `simd_horizontal_pair_for_each_lane`, `simd_trio_for_each_lane`, `simd_reduce`, and `simd_reduce_bool`.
- `bool_to_zero_or_max_uint`: materializes vector mask lane values from booleans.
- `codegen_intrinsic_call`: top-level Rust intrinsic dispatcher.
- `codegen_float_intrinsic_call`: lowers math intrinsics to Cranelift ops, local f16/f128 helpers, compiler-builtins, or libcalls.
- `codegen_regular_intrinsic_call`: handles the broad non-SIMD, non-float intrinsic set.

## Control Flow

`codegen_intrinsic_call` looks at the intrinsic symbol. Names starting with `simd_` go to the SIMD submodule. Recognized float math intrinsics are handled by `codegen_float_intrinsic_call` and then branch to the target block. All others go through `codegen_regular_intrinsic_call`.

`codegen_float_intrinsic_call` maps rustc symbols to function names, argument counts, Rust types, and Cranelift types. It uses native Cranelift operations for fma, copysign, floor, ceil, trunc, nearest, and sqrt where available; local f16/f128 helpers where Cranelift lacks lowering; and libcalls or compiler-builtins for remaining math functions.

`codegen_regular_intrinsic_call` is a large match. It handles traps and breakpoints, memory copies/sets, size and alignment of DSTs, vtable size/alignment, exact division, saturating and rotating integer ops, pointer arithmetic and masks, bit operations, validity assertions, volatile operations, pointer offset differences, caller location, fences, atomics, floating min/max/abs variants, catch-unwind lowering, fast/algebraic float binops, unchecked float-to-int casts, raw equality and byte comparison, black_box, variadic rejection, cold paths, return address, and fallback body selection for non-must-override intrinsics.

Most successful regular intrinsic paths write `ret`, then jump to `destination`. Some paths return early after emitting panic/trap/unwind-specific control flow.

## Dependencies

The module depends on Cranelift IR instructions and exception table types, rustc intrinsic symbols, generic arguments and layout validity checks, panic strategy, local modules for casts, f16/f128 operations, debug/unwind tags, numeric operations, vtables, unsizing, memory operations through Cranelift builder helpers, and the architecture-specific LLVM intrinsic modules.

## Integration Points

Function lowering calls `codegen_intrinsic_call` when MIR invokes intrinsic instances. LLVM intrinsic handling is exposed to other code through the re-export. The module ties together scalar codegen, SIMD codegen, panic lowering, atomics, unwinding support, libcall emission, and fallback to ordinary item instances for intrinsics that have fallback bodies.

## Risks

- Some FIXME paths intentionally have incomplete semantics, including exact-div trapping, nonzero ctlz/cttz trapping, volatile precision for memory ops, unaligned volatile handling, nontemporal stores, black_box semantics, and 128-bit atomics.
- Atomic type validation traps after reporting an error to avoid verifier failures.
- `catch_unwind` has separate paths for aborting and unwinding panic strategies and constructs exception tables manually.
- f16/f128 support depends on helper functions and temporary f16-to-f32 promotion for some operations.
- Intrinsics marked `must_be_overridden` must be handled here; missing one causes a span bug.

## Test/Build Signals

Signals include compiler intrinsic test suites for memory intrinsics, atomics, pointer arithmetic, validity assertions, float math, f16/f128 behavior, catch_unwind with and without unwinding, raw equality for zero/small/large sizes, and fallback-body intrinsics. Build/verifier failures commonly indicate wrong Cranelift value types, missing destination jumps, invalid atomic types, or mismatched aggregate return layouts.
