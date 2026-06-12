# Research: sources/rust/library/std/src/sys/pal/unix/stack_overflow.rs

## Purpose
This file implements Unix stack overflow detection and handler setup across supported Unix targets, with fallback no-op behavior on unsupported targets and a Cygwin-specific vectored exception path.

## Important APIs and Data Structures
It exports `init` and `cleanup` from an internal implementation module and defines `Handler`, whose drop tears down per-thread handler state. Supported Unix implementations install alternate signal stacks, guard-page tracking, and SIGSEGV/SIGBUS handlers. Cygwin reserves stack space and installs a vectored exception handler.

## Control Flow
On supported Unix targets, `init` records page size, installs or records the main guard page, skips pretty signal handling under `panic = "immediate-abort"`, and installs signal handlers only if defaults are active. `make_handler` optionally records the current guard page and installs a sigaltstack. The signal handler checks whether the fault address lies in the recorded guard range; if so, it prints a stack overflow message and aborts, otherwise it restores the default signal action. `drop_handler` disables and unmaps the alternate stack and removes thread info.

## Dependencies
The implementation depends on `libc` signal, pthread, mmap, mprotect, munmap, and platform stack-query APIs; `unix::conf::page_size`; and the sibling `thread_info` module where enabled.

## Integration Points
Unix runtime initialization calls `stack_overflow::init`, cleanup calls `cleanup`, and thread setup can create per-thread `Handler` values to install alternate signal stacks.

## Risks
The code is highly target-specific and signal-safety-sensitive. The signal handler must avoid non-async-signal-safe operations except for carefully prepared data. Guard-page placement differs across Linux, musl, BSDs, macOS, Solaris, illumos, and fallback targets. Returning from signal handlers is intentionally pragmatic but technically delicate.

## Test and Build Signals
No direct tests exist here. Build cfg coverage, stack overflow runtime tests, and target-specific CI are the main validation signals.
