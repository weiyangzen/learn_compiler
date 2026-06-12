# Research: sources/rustc_codegen_gcc/src/builder.rs

## Purpose

`builder.rs` implements rustc's `BuilderMethods` and related backend builder traits over libgccjit. It is the main MIR instruction lowering surface for control flow, arithmetic, casts, memory operations, calls, exceptions, atomics, and SIMD helpers.

## Important APIs/Data Structures

- `Builder<'a, 'gcc, 'tcx>` stores the shared `CodegenCx`, current GCC `Block`, current debug `Location`, and a local-value counter.
- `BuilderMethods` implementation covers block creation, terminators, arithmetic, loads/stores, GEPs, casts, comparisons, memory intrinsics, aggregate operations, EH hooks, atomics, calls, and immediate conversions.
- Helper methods such as `function_call()`, `function_ptr_call()`, `check_call()`, `check_ptr_call()`, `check_store()`, `assign_to_var()`, and `fptoint_sat()` adapt rustc SSA expectations to libgccjit limitations.
- `ToGccComp` maps rustc integer and floating predicates to `ComparisonOp`.
- `ToGccOrdering` maps rustc `AtomicOrdering` to GCC `__ATOMIC_*` integer constants.

## Control Flow

The builder is created with `BuilderMethods::build()`, which records the current function in `CodegenCx` and starts emitting into a GCC block. Terminators call libgccjit block-ending APIs; some operations such as `select()`, `write_operand_repeatedly()`, and atomic extrema synthesize additional blocks and then update `self.block` so rustc's builder state remains coherent. Calls distinguish declared GCC functions from function pointers by consulting `CodegenCx::functions`, then cast or adjust arguments, including special LLVM intrinsic compatibility hooks. Loads and many arithmetic operations assign intermediate expressions to locals to keep values block-local and avoid deeply nested GCC expressions.

## Dependencies

This file depends on libgccjit core types and operations, rustc SSA traits, MIR operand/place helpers, `rustc_abi`, `rustc_apfloat` for saturating float-to-int bounds, `CodegenCx`, ABI conversion in `abi.rs`, type conversion in `type_of.rs`, common type helpers in `common.rs`, LLVM intrinsic adaptation in `intrinsic::llvm`, and diagnostic structs in `errors.rs`.

## Integration Points

`base.rs` uses `Builder` as the mono-item predefine/define backend. `coverageinfo.rs` and `debuginfo.rs` add builder trait implementations for coverage and debug variable hooks. `consts.rs` and `declare.rs` supply statics/functions that builder calls and memory operations consume. The intrinsic modules rely on vector, cast, call, and reduction helpers exposed here.

## Risks

Many paths are partial or workaround-heavy: variadic `va_arg`, vector splat on some builds, MSVC funclets, catch pads, cleanup pads, and several reassociation reductions are unimplemented. `ashr()` currently uses logical-shift helper behavior. Metadata hooks for range, nonnull, lifetime, and invariant loads are mostly placeholders. Pointer/function transmutation relies on libgccjit API gaps. Atomic min/max are implemented with compare-exchange loops, and pointer provenance for atomic RMW is noted as unresolved. Fast-math flags cannot be represented per operation.

## Test/Build Signals

Signals include MIR-heavy UI tests for branches, switches, invokes, unwinding, integer and float arithmetic, pointer casts, volatile and atomic memory operations, memcpy/memmove/memset, aggregate insert/extract, function pointer calls, SIMD shuffles/reductions, saturating casts, and explicit-tail-call diagnostics. Both `feature = "master"` and non-master builds should be checked because several vector and EH paths differ.
