# Research: sources/rust/src/tools/miri/src/shims/unwind.rs

## Purpose

This file implements Miri's Rust unwinding runtime hooks. It models `catch_unwind`, the `miri_start_unwind` intrinsic used by `libpanic_unwind`, and stack-pop behavior that turns an interpreter unwind into a caught panic callback.

## Important APIs and Data Structures

- `CatchUnwindData` stores the catch callback function pointer, callback data argument, original destination place, and return basic block for a frame created by `catch_unwind`.
- `VisitProvenance for CatchUnwindData` preserves provenance for stored callback/data/destination references.
- `handle_miri_start_unwind` reads the panic payload and pushes it onto the active thread's unwind payload stack.
- `handle_catch_unwind` calls the try function and tags the current frame with catch metadata when panic strategy is unwind.
- `handle_stack_pop_unwind` detects when unwinding pops a catch frame, writes the caught return value, pops the payload, and calls the catch function.

## Control Flow

`handle_catch_unwind` reads `try_fn`, `data`, and `catch_fn`, calls `try_fn(data)` with Rust ABI, writes a default zero result to the destination, and stores `CatchUnwindData` in the current frame only when the target panic strategy is unwind. Normal return therefore leaves the zero result intact. `handle_miri_start_unwind` stores the panic payload and returns on the unwind edge, initiating interpreter unwinding. During stack popping, `handle_stack_pop_unwind` checks whether the popped frame has catch metadata and whether the interpreter is currently unwinding. If so, it writes `1` as the catch result, retrieves the latest payload, calls `catch_fn(data, payload)`, and returns `ReturnAction::NoJump` because a new frame has been pushed. Otherwise it returns normal stack-pop behavior.

## Dependencies

The file depends on Miri frame metadata, active-thread unwind payload storage, function-pointer resolution, interpreter function-call machinery, MIR return/unwind continuations, Rust ABI selection, target panic strategy, scalar/place writes, and provenance visiting.

## Integration Points

The cross-platform shim/intrinsic layer calls these methods for panic runtime hooks. `libpanic_unwind` delegates native unwinding to `miri_start_unwind`, and Rust's `catch_unwind` intrinsic is modeled here. Frame extra data is consumed by the interpreter's stack-pop path.

## Risks

Correctness relies on payload stack discipline: every started unwind that reaches a catch frame must have a payload to pop. `catch_fn` is called with an unreachable unwind action and must not unwind. Behavior differs for `panic=abort`, where catch metadata is not installed. The payload representation is Miri-specific: a pointer to the boxed panic object expected by `__rust_panic_cleanup`.

## Test and Build Signals

Build signals are successful compilation of Miri's interpreter with frame-extra unwind metadata. Runtime signals include `catch_unwind` returning `0` on normal completion and `1` on caught panic, nested panic/catch payload ordering, `panic=abort` behavior, `__rust_panic_cleanup` compatibility, and diagnostics if a catch callback unexpectedly unwinds.
