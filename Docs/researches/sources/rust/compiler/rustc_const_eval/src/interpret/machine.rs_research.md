# Research: sources/rust/compiler/rustc_const_eval/src/interpret/machine.rs

## Purpose

This file defines the abstract-machine interface for the interpreter. It specifies the associated types, constants, and hooks that let CTFE, const propagation, Miri, or other machines customize memory, provenance, function calls, intrinsic handling, validation, pointer behavior, stack storage, tracing, floating-point policy, and lifecycle events while sharing the common interpreter core.

## Important APIs/data structures

- `ReturnAction::{Normal,NoJump,NoCleanup}` communicates post-frame-pop behavior back to stack unwinding/return code.
- `RetagMode::{Default,TwoPhase,FnEntry,Raw,None}` describes the active retagging context for aliasing models.
- `MayLeak` marks memory kinds that may be leaked.
- `AllocMap` abstracts allocation-map storage and supports both normal mutable maps and internally mutable maps through `get_or`/`get_mut_or`.
- `Machine<'tcx>` is the central trait. Its associated types include memory kind, provenance, extra provenance data, extra function values, frame/allocation extras, allocation bytes, and memory map.
- `Machine` constants include `GLOBAL_KIND`, `PANIC_ON_ALLOC_FAIL`, and `ALL_CONSTS_ARE_PRECHECKED`.
- Hook groups cover alignment/validity, MIR loading and calls, intrinsic calls, panic/unwind handling, pointer arithmetic/provenance, global/local allocation adjustment, memory access/deallocation, retagging, in-place argument protection, stack access and frame lifecycle, local read/write events, allocation salts, union range caching, allocation defaults, and tracing.
- `compile_time_machine!` is a macro implementing the shared CTFE/const-prop machine defaults.

## Control flow

The common interpreter calls `Machine` hooks at policy boundaries. Function-call dispatch asks `find_mir_or_eval_fn` whether to enter MIR or let the machine handle the call directly. Intrinsic dispatch asks `call_intrinsic` for machine-specific behavior. Memory access calls global, allocation, read, write, deallocation, pointer-adjustment, and provenance hooks. Stack manipulation calls frame initialization and before/after push/pop hooks, with `after_stack_pop` returning a `ReturnAction`. Retagging operations can route through `with_retag_mode` and `retag_ptr_value`.

The `compile_time_machine!` macro supplies defaults for compile-time evaluators: CTFE provenance, no mutable copied globals, no extra function values, simple allocation/frame extras, no target-feature checking, no unwinding, fused multiply-add, borrowed global allocation adjustment, direct provenance-to-allocation mapping, integer-to-pointer casts without dereferenceable provenance, and a stable CTFE allocation salt.

## Dependencies

- Interpreter primitives: allocations, memory kinds, frames, places, operands, pointers, provenance, ranges, and errors.
- rustc type, MIR, ABI, layout, allocation, and query APIs.
- `rustc_apfloat` for machine-customizable float behavior.
- `tracing` through `EnteredTraceSpan`.
- `rustc_data_structures::fx::FxIndexMap` in the compile-time machine macro.

## Integration points

- `InterpCx` stores one `M: Machine` and delegates stack access, MIR loading, unwinding, tracing, float policy, and many memory/pointer decisions to it.
- Memory modules use allocation-map, provenance, access, deallocation, global-adjustment, and leak hooks.
- Intrinsic and arithmetic modules use `binary_ptr_op`, float hooks, intrinsic-call hooks, and target-feature checks.
- Miri can implement richer provenance, aliasing, retagging, extra functions, and nondeterminism by overriding these hooks.
- CTFE and const propagation share the macro-provided baseline and then add their own required hooks outside this file.

## Risks

- `Machine` is a broad semantic contract; default behavior that is right for CTFE may be wrong for Miri or another machine if a hook is not overridden.
- Provenance hooks must preserve allocation identity and dereferenceability rules. `ptr_get_alloc` in particular must return the provenance's `AllocId` when one is present.
- Memory access hooks are intentionally skipped during validation for some paths, so machines must not rely on them for validation-only guarantees.
- `after_stack_pop` defaults to asserting no unwinding, which is only valid for machines that do not support unwinding.
- `protect_in_place_function_argument` writes uninit by default; aliasing models with stronger semantics may need to override it.
- `AllocMap::get_or` allows mutation through a shared reference, so implementations must carefully uphold internal consistency.

## Test/build signals

- Build errors in this file often indicate changes in interpreter-wide hook signatures, rustc MIR/layout APIs, or provenance/allocation types.
- CTFE tests exercise the `compile_time_machine!` defaults for global allocation, pointer casts, extern statics, overflow checks, and fused multiply-add.
- Miri-style tests are the stronger signal for custom hooks: retagging, memory access checks, pointer exposure, unwinding, extra functions, and allocation leaks.
- Unit or integration tests around allocation-map caching should stress `contains_key`, `get_or`, `get_mut_or`, insertion, removal, and shared-reference access behavior.
