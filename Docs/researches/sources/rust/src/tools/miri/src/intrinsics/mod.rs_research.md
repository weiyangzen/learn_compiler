# Research: sources/rust/src/tools/miri/src/intrinsics/mod.rs

## Purpose

`intrinsics/mod.rs` is the top-level Miri intrinsic dispatcher. It decides whether to use rustc's core intrinsic evaluator, Miri's custom intrinsic emulation, or a verified fallback MIR body. It also defines common argument-count validation and routes atomic, SIMD, math, memory, provenance, control-flow, and miscellaneous intrinsics.

## Important APIs/Data Structures

- Submodules: `atomic`, `math`, and `simd`.
- `pub use self::atomic::AtomicRmwOp` exposes atomic RMW descriptions to other code.
- `check_intrinsic_arg_count` enforces fixed arity and reports UB on mismatch.
- `EvalContextExt::call_intrinsic` is the `Machine` hook entry point.
- `EvalContextExt::emulate_intrinsic_by_name` dispatches Miri-specific names and returns `EmulateItemResult`.

## Control Flow

`call_intrinsic` first honors `force_intrinsic_fallback` when a fallback is allowed. It then lets rustc's `eval_intrinsic` handle core intrinsics. If that fails, it forces the destination to an allocation, dispatches by name, and interprets the returned `EmulateItemResult`: return to block, unwind, already jumped, unsupported, or fallback body.

`emulate_intrinsic_by_name` strips `atomic_` and `simd_` prefixes for submodule dispatch. It directly handles `abort`, `catch_unwind`, volatile load/store/set-memory, `ptr_mask`, `is_val_statically_known`, `breakpoint`, and assert intrinsics. Unknown names are delegated to `emulate_math_intrinsic`.

Fallback bodies are only accepted when the intrinsic is not `must_be_overridden` and carries the `#[miri::intrinsic_fallback_is_spec]` attribute; otherwise Miri reports unsupported intrinsic behavior.

## Dependencies

The module depends on rustc MIR control-flow types, type instances, symbols, random number generation, and interpreter destination/return APIs. It imports extension traits from atomic, math, SIMD, shims, panic/unwind handling, memory copy/deref helpers, and diagnostics. `EmulateItemResult` comes from the shim layer and provides a shared return protocol for emulation code.

## Integration Points

`machine.rs` implements `Machine::call_intrinsic` by delegating to this module. Atomic and SIMD submodules are reached by prefix convention. Math support is the default fallback inside Miri's intrinsic emulation. Panic/unwind shims integrate through `handle_catch_unwind`, `return_to_block`, and `unwind_to_block`. Volatile and provenance operations use core interpreter memory and pointer APIs.

## Risks

The dispatcher's correctness depends on rustc intrinsic naming and fallback-body attributes. Forcing destination allocation may allocate for values that could otherwise be immediate, which the file notes as a FIXME. `is_val_statically_known` deliberately returns random booleans to avoid creating false compile-time guarantees. Fallback bodies are rejected unless marked spec-accurate because otherwise Miri could miss UB checks or non-deterministic behavior.

## Test/Build Signals

Signals include Miri intrinsic tests for arity errors, fallback gating, volatile memory behavior, pointer masking provenance preservation, random static-known behavior, catch-unwind control flow, breakpoint/abort termination, and coverage that unsupported intrinsics produce clear errors. Build coverage must include submodule dispatch and `Machine::call_intrinsic` integration.
