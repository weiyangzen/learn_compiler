# Research: sources/rust/tests/mir-opt/async_closure_shims.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: function `block_on`; function `call`; function `call_mut`; function `call_once`; function `call_normal`; function `call_normal_mut`; function `main`.
- Function surface: `block_on`, `call`, `call_mut`, `call_once`, `call_normal`, `call_normal_mut`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `block_on`, `call`, `call_mut`, `call_once`, `call_normal`, `call_normal_mut`, `main`.
- Notable call-like expressions or macro invocations include `allow`, `pin`, `from_waker`, `noop`, `as_mut`, `poll`, `Ready`, `AsyncFn`, `f`, `AsyncFnMut`, `AsyncFnOnce`, `Fn`, `FnMut`.

## Dependencies
- `use` imports: `std::future::Future`; `std::ops::{AsyncFn, AsyncFnMut, AsyncFnOnce}`; `std::pin::pin`; `std::task::*`.
- Crate attributes include `allow(unused)`.

## Integration Points
- edition: edition:2021
- EMIT_MIR targets: // EMIT_MIR async_closure_shims.main-{closure#0}-{closure#0}.coroutine_closure_by_move.0.mir; // EMIT_MIR async_closure_shims.main-{closure#0}-{closure#0}-{closure#0}.built.after.mir; // EMIT_MIR async_closure_shims.main-{closure#0}-{closure#0}-{synthetic#0}.built.after.mir; // EMIT_MIR async_closure_shims.main-{closure#0}-{closure#1}.coroutine_closure_by_ref.0.mir; // EMIT_MIR async_closure_shims.main-{closure#0}-{closure#1}.coroutine_closure_by_move.0.mir; // EMIT_MIR async_closure_shims.main-{closure#0}-{closure#1}-{closure#0}.built.after.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: edition:2021; skip-filecheck.
- MIR dump expectations present (7 `EMIT_MIR` lines).
