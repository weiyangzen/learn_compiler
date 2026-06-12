# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/cygtls.h

## Purpose

`cygtls.h` defines Cygwin's private thread-local storage layout, per-thread libc/local buffers, signal-wait state, exception helper machinery, and TLS access macros. It is an ABI-sensitive header used by generated TLS-offset code and low-level signal/exception paths.

## Important APIs and Data Structures

- `CYGTLS_INITIALIZED`, `TLS_STACK_SIZE`, `TP_NUM_C_BUFS`, and `TP_NUM_W_BUFS` define TLS state markers and buffer capacities.
- `tls_pathbuf` owns per-thread temporary narrow and wide path buffers allocated from a TLS heap.
- `_local_storage` stores per-thread buffers for passwd, dlfcn errors, mount iteration, select state, strerror, timezone, signal names, network database results, thread names, setmode, timers, path buffers, and tty text.
- `waitq` represents a wait request with PID, options, status, event handles, rusage pointer, and next link.
- `_cygtls` contains `_reent`, local storage, signal handler state, masks, alt stack, signal event, context, thread IDs, pthread/cygthread pointers, wait queue, current signal, in-Cygwin counters, lock state, saved return-address stack, and exception flags.
- `_my_tls` maps the current TEB stack base to the `_cygtls` block.
- `san` and the `__try`/`__except`/`__endtry` macros implement custom SEH integration.
- `wait_signal_arrived` is an RAII marker for signal-aware waits.

## Control Flow

Thread startup initializes `_cygtls` through `init_thread()` or `call()`, sets up local libc state, and registers signal-related data. Signal delivery and interruption paths use `interrupt_now()`, `interrupt_setup()`, `call_signal_handler()`, `get_signal_arrived()`, and the wait flags to coordinate with blocking operations. Exception-protected code uses the custom `__try` macros, which install SEH handler metadata and a `san` object so the exception path can restore context and set `errno`.

## Dependencies

The header depends on POSIX signal, passwd/group, time, mount, setjmp, and ucontext types; `cygthread.h`; optional `thread.h`; Windows TEB, HANDLE, CONTEXT, event, and SEH/assembler details; `cygerrno.h`; `ntdll.h`; and generated `__CYGTLS_PADSIZE__`/TLS offset assumptions.

## Integration Points

It is central to signal delivery, pthread integration, C library reentrancy, path conversion scratch buffers, select/wait interruption, exception-to-errno conversion, fork fixup, and cygserver IPC signal-event sharing. The comment markers and packed layout support the `gentls_offsets` build step.

## Risks

Layout changes are high risk: comments explicitly warn that `_reent` must stay at offset zero, selected fields are consumed by assembly, `ucontext_t` must remain 16-byte aligned, and `gentls_offsets` depends on public markers. The spin lock in `_cygtls::lock()` is architecture-specific. Signal events are lazily created and can race if locking rules are violated. The custom SEH macros are compiler/architecture sensitive.

## Test and Build Signals

Build signals include successful `gentls_offsets` generation, correct x86_64/aarch64 assembly branches, and compilation of signal/exception users. Runtime signals include correct per-thread errno/reent behavior, signal interruption of waits, stable alternate-stack handling, fork TLS fixup, no path-buffer leaks, and exception paths setting `errno` without corrupting context.
