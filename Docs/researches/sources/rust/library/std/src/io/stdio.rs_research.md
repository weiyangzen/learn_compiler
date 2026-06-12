# Research: sources/rust/library/std/src/io/stdio.rs

## Purpose

`stdio.rs` implements standard input, output, and error handles for `std::io`. It wraps raw platform stdio objects with synchronization, buffering, public handle types, output capture hooks for tests, print macro internals, terminal detection, and shutdown cleanup for stdout.

## Important APIs/Data Structures

- Raw wrappers: `StdinRaw`, `StdoutRaw`, and `StderrRaw` around `crate::sys::stdio` handles.
- Public handles: `Stdin`, `Stdout`, and `Stderr`.
- Lock guards: `StdinLock<'a>`, `StdoutLock<'a>`, and `StderrLock<'a>`.
- Globals: `OnceLock<Mutex<BufReader<StdinRaw>>>` for stdin, `STDOUT: OnceLock<ReentrantLock<RefCell<LineWriter<StdoutRaw>>>>`, and a static reentrant stderr lock.
- Output capture state: thread-local `OUTPUT_CAPTURE: Cell<Option<Arc<Mutex<Vec<u8>>>>>` plus `OUTPUT_CAPTURE_USED`.
- Public functions: `stdin`, `stdout`, `stderr`, `set_output_capture`, `try_set_output_capture`, and `IsTerminal::is_terminal`.
- Internal functions: raw constructors, `handle_ebadf`, `cleanup`, `print_to`, `print_to_buffer_if_capture_used`, `attempt_print_to_stderr`, `_print`, and `_eprint`.

## Control Flow

Raw stdio wrappers delegate reads/writes to `sys::stdio` and route bad-file-descriptor errors through `handle_ebadf`. On detached or unavailable standard handles, reads become EOF-like success and writes become successful no-ops.

`stdin()` initializes a global mutex-protected `BufReader<StdinRaw>`. `Stdin::lock` returns a guard with a `'static` lifetime because the underlying mutex is static. `Stdin` and `&Stdin` trait impls lock for each operation, while `StdinLock` directly delegates to the buffered reader and implements `BufRead`.

`stdout()` initializes a reentrant lock over `LineWriter<StdoutRaw>`. `Stdout` and `&Stdout` write impls lock per operation, while `StdoutLock` writes through the held guard. `cleanup()` flushes and replaces stdout buffering with a zero-capacity line writer during shutdown, avoiding deadlock if a lock was leaked by using `try_lock`.

`stderr()` returns a reentrant lock over unbuffered `StderrRaw`. Its impls mirror stdout without line buffering or cleanup registration.

Output capture checks the relaxed global flag before accessing TLS. Printing removes the local sink while writing to avoid recursive capture on recursive panic/print, then restores it. If capture is unavailable, printing falls back to global stdout/stderr. `_print` and `_eprint` are the hidden hooks used by print macros outside tests.

`IsTerminal` is sealed and implemented by macro for `File` and all stdio handles/locks, delegating detection to `crate::sys::io::is_terminal`.

## Dependencies

The file depends on local `io` traits and buffered types from `io/mod.rs`, especially `BufReader`, `LineWriter`, `Read`, `Write`, `BufRead`, `IoSlice`, `IoSliceMut`, and `BorrowedCursor`.

It depends on `crate::sys::stdio` for raw standard streams and EBADF detection, and on `crate::sys::io` for terminal detection. Synchronization uses `Mutex`, `MutexGuard`, `OnceLock`, `ReentrantLock`, `ReentrantLockGuard`, `Arc`, `RefCell`, atomics, and TLS.

## Integration Points

`io/mod.rs` publicly reexports `stdin`, `stdout`, `stderr`, their handle and lock types, `IsTerminal`, and hidden print/output-capture functions. Print macros use `_print` and `_eprint`; result termination and panic paths can use `attempt_print_to_stderr`.

The test crate integrates with output capture through `set_output_capture` and `try_set_output_capture`. Platform stdio behavior is abstracted behind `sys::stdio`.

## Risks

Locking behavior is central. Stdin uses a poisoning mutex but recovers poisoned guards with `into_inner`; stdout and stderr use reentrant locks because printing can be recursive. Regressions can deadlock printing, panic reporting, or concurrent tests.

Output capture intentionally uses relaxed atomics because it only needs same-thread ordering. Misunderstanding this could lead to unnecessary synchronization changes or missed TLS access constraints during destruction.

`handle_ebadf` silently maps EBADF to success/EOF-like behavior for std handles. This is important for detached consoles but can hide unexpected closed-handle conditions.

Stdout cleanup must not block forever if a lock was leaked. The `try_lock` behavior is part of shutdown robustness.

## Test/Build Signals

`stdio/tests.rs` checks unwind-safety marker impls, verifies that panics while locks are held do not poison or permanently break future locking, and confirms cross-thread mutual exclusion for stdin, stdout, and stderr locks.

Build signals include cfg differences for test `_print`/`_eprint`, platform stdio availability, and successful sealed `IsTerminal` implementations for all listed handle types.
