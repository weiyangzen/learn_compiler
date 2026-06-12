# Research: sources/rust/library/std/src/panicking.rs

## Purpose

`panicking.rs` implements the runtime side of `std` panics: global panic hooks, default panic output, panic-count tracking, catch/resume unwind shims, the `panic_handler` lang item entry, and the final handoff to the linked panic runtime.

## Important APIs/Data Structures

- `Hook` stores either the default hook or a boxed custom hook, protected by the global `HOOK: RwLock<Hook>`.
- `set_hook`, `take_hook`, and unstable `update_hook` manage the process-global hook.
- `default_hook` formats thread, OS thread id, source location, payload, and optional backtrace output.
- `panic_count` tracks per-thread panic nesting and a global always-abort flag, with an immediate-abort stub variant.
- `catch_unwind` uses a local `Data<F, R>` union plus `intrinsics::catch_unwind`, `do_call`, and `do_catch` to move either a return value or boxed panic payload across the intrinsic boundary.
- `panic_handler`, `begin_panic`, `panic_with_hook`, `resume_unwind`, and `rust_panic` are the panic entry and dispatch path.

## Control Flow

Hook management rejects changes from already panicking threads. `set_hook` atomically replaces the hook and drops the old one after replacement. `take_hook` restores `Hook::Default` and returns the prior callable. `update_hook` holds the write lock while wrapping the previous hook in a new custom hook.

The default hook chooses a backtrace mode from `PanicHookInfo`: forced-off wins, double panics force full backtraces where supported, otherwise `std::panic::get_backtrace_style` decides. It writes a buffered panic header through captured test output or platform panic stderr, then prints or suppresses backtraces.

Normal formatted panics enter through `panic_handler`, which wraps either a static string or lazily formatted message as a `PanicPayload`, then calls `panic_with_hook`. Non-format payload panics enter through `begin_panic`, which wraps arbitrary `Any + Send` data. `panic_with_hook` increments panic count, aborts on always-abort or panic-in-hook conditions, invokes the current hook unless default output is unavailable, marks hook completion, aborts non-unwinding panics, and calls `rust_panic`. `rust_panic` calls `__rust_start_panic` for unwinding runtimes or aborts for immediate-abort mode.

## Dependencies

This module depends on compiler/runtime symbols `__rust_start_panic` and `__rust_panic_cleanup`, `core::panic::PanicPayload`, `intrinsics::catch_unwind`, `PanicHookInfo` and `BacktraceStyle` from `std::panic`, `thread` metadata, `process::abort`, platform backtrace and stdio hooks, output capture used by tests, atomics, TLS, and `nonpoison::RwLock`.

## Integration Points

`panic.rs` exposes the safe public API while this file owns the implementation. The compiler's panic lang item targets `begin_panic`, and the crate-level `#[panic_handler]` routes core panic messages here. Panic runtimes must provide the cleanup and start symbols used by `catch_unwind` and `rust_panic`. Libtest integrates through `try_set_output_capture`, and platform code integrates through `panic_output` and backtrace locking/printing.

## Risks

The catch-unwind implementation relies on unsafe union field discipline and correct panic-runtime cleanup symbols. Panic count invariants are subtle because they mix a global fast path, thread-local state, recursive hook detection, and fork-safe always-abort behavior. Hook invocation can recursively panic, forcing abort behavior with reduced formatting to avoid more user code. Default output is best-effort and may be suppressed when platform panic output is unavailable. Non-unwinding panics and immediate-abort builds bypass ordinary unwinding guarantees.

## Test/Build Signals

Important signals include builds for `panic=unwind`, `panic=abort`, and `panic=immediate-abort`; hook API tests for set, take, update, and panicking-thread rejection; double-panic and panic-in-hook abort tests; `catch_unwind` success and payload recovery tests; libtest output-capture behavior; platform backtrace formatting tests; and runtime symbol/linkage tests that verify panic runtimes satisfy the required ABI.
