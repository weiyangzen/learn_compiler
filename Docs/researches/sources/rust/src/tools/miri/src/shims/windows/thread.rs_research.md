# Research: sources/rust/src/tools/miri/src/shims/windows/thread.rs

## Purpose

This file implements Windows thread creation and single-object waiting for Miri. It translates `CreateThread` into Miri's regular-thread startup mechanism and `WaitForSingleObject` into a Miri thread join for supported thread handles.

## Important APIs/data structures

- `EvalContextExt::CreateThread` decodes Windows thread-creation arguments and returns a Miri `ThreadId`.
- `EvalContextExt::WaitForSingleObject` waits for a `Handle::Thread` or current-thread pseudo-handle.
- `Handle` and `PseudoHandle` from `handle.rs` define accepted wait targets.
- `ExternAbi::System { unwind: false }` is used for the created thread's start routine ABI.

## Control flow

`CreateThread` reads the security pointer, stack size, start routine, function argument, flags, and optional thread-id output pointer. Stack size is validated but ignored. The only accepted flag values are zero and `STACK_SIZE_PARAM_IS_A_RESERVATION`, because stack reservation has no effect when Miri ignores the stack-size parameter. Non-null security attributes are unsupported.

After validation, `CreateThread` calls `start_regular_thread`, passing the optional output location for the thread id, the system ABI start function, the argument immediate, and a `u32` return layout.

`WaitForSingleObject` reads a structured handle and timeout. It accepts a real thread handle or `GetCurrentThread` pseudo-handle; the latter resolves to the active thread and can deadlock like current Windows behavior. Non-infinite timeouts are unsupported. The function then calls `join_thread` and writes `WAIT_OBJECT_0` on successful completion.

## Dependencies

The file depends on `rustc_abi::ExternAbi`, Miri thread management methods, and Windows handle decoding from `handle.rs`. It resolves Windows constants through `eval_windows_u32` and `eval_windows`.

## Integration points

`foreign_items.rs` calls `CreateThread` and wraps the returned `ThreadId` into `Handle::Thread`. It also calls `WaitForSingleObject` for Windows wait imports. `CloseHandle` in `handle.rs` later detaches thread handles, so thread handle lifetime spans these modules.

## Risks

The implementation omits many Win32 thread features: security attributes, custom stack behavior, creation-suspended semantics, non-infinite waits, process waits, event waits, mutex waits, and other waitable object types. Because `WaitForSingleObject` joins only threads, passing file or other handles aborts through `invalid_handle`.

The current-thread wait path intentionally joins the active thread, reflecting observed Windows deadlock behavior, but this can stall interpreted execution.

## Test/build signals

There are no local tests. Runtime guards reject unsupported flags, non-null security attributes, invalid handles, and non-infinite timeouts. Build success depends on `start_regular_thread` and `join_thread` accepting the ABI/layout contracts used here.
