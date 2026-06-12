# Research: sources/valgrind/coregrind/m_libcassert.c

## Purpose

`m_libcassert.c` implements Valgrind core assertion, panic, unimplemented-feature, scheduler-status, and process-exit support. It is the fatal diagnostic path used when Valgrind itself or a tool detects an impossible condition and needs to print useful state before terminating.

## Important APIs/data structures

- `GET_STARTREGS(srP)` is an architecture-specific macro family that captures host PC, SP, frame/link registers, and selected extra registers for stack unwinding after a panic.
- `VG_(exit_now)(status)` performs the raw OS exit syscall with minimal dependencies.
- `VG_(exit)(status)` and `VG_(client_exit)(status)` route through `exit_wrk`, optionally notifying or terminating gdbserver.
- `VG_(show_sched_status)(host_stacktrace, stack_usage, exited_threads)` prints scheduler and thread state.
- `VG_(assert_fail)(isCore, expr, file, line, fn, format, ...)` formats assertion failures and terminates.
- `VG_(core_panic_at)`, `VG_(core_panic)`, and `VG_(tool_panic)` report impossible conditions for core or tool contexts.
- `VG_(unimplemented)(format, ...)` emits a user-facing unimplemented functionality report and exits.
- `report_and_quit()` centralizes stack/status output, address-space checks under debug logging, XML closure, bug-report guidance, and final exit.

## Control flow

Fatal exits go through `exit_wrk`, which prevents recursive gdbserver handling, optionally stops in vgdb on abnormal Valgrind exits, terminates gdbserver resources if initialized, and then calls `VG_(exit_now)`. Assertion and panic paths first guard against recursion, choose the reporting component and bug address, print the primary failure text, optionally print formatted details, then call `report_and_quit`.

`show_sched_status_wrk` optionally captures a host stack trace using `GET_STARTREGS`, prints the current scheduler state, walks non-empty thread slots, prints guest stack traces, reports client and Valgrind stack usage, and can also report inner-Valgrind thread state when present. `VG_(unimplemented)` follows a simpler path: close XML output if needed, print explanatory user messages, show scheduler status without host stack details, and exit.

## Dependencies

This file depends on many core subsystems because it is the diagnostic aggregator: debug logging, syscall numbers and wrappers, thread state, gdbserver, address-space management, libc base/print/proc helpers, machine register access, stack tracking, stack traces, syscalls, syswrap, tool metadata, and command-line options.

## Integration points

Assertion macros and panic helpers declared in `pub_core_libcassert.h` call into this module. The scheduler, gdbserver, stacktrace, aspacem, XML output, and tool metadata subsystems all feed information into fatal reports. `VG_(exit_now)` is also used where normal exit machinery would introduce unwanted dependencies.

## Risks

This code runs when the process may already be corrupted, so recursion guards and dependency choices are critical. Architecture-specific inline assembly in `GET_STARTREGS` must preserve enough state and use correct clobbers on every supported platform. Printing stack traces from a failing stacktrace or debuginfo path can itself fail. XML output is manually closed on fatal paths. gdbserver stop-at-exit behavior must avoid recursive exits and must not run before gdbserver is initialized.

## Test/build signals

Build coverage requires every supported `VGP_*` branch to compile its `GET_STARTREGS` macro and every supported OS to compile the correct exit syscall path. Runtime signals include useful assertion output, no recursion on nested assertion failures, scheduler status printing before and after scheduler initialization, optional host stack traces, correct XML closure, gdbserver cleanup on normal and abnormal exits, and `VG_(unimplemented)` producing a clear user-facing message.
