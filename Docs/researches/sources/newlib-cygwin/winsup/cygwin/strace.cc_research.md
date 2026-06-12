# Research: sources/newlib-cygwin/winsup/cygwin/strace.cc

## Purpose
This file implements Cygwin's runtime tracing bridge to the external strace/debugger interface plus system-error console output. It formats trace lines with process/thread/time/function metadata and emits them through `OutputDebugString`.

## Important APIs/data structures
- Global object: `class strace NO_COPY strace`.
- Main methods: `strace::activate`, `dll_info`, `microseconds`, `vsprntf`, `write`, `write_childpid`, `vprntf`, `prntf`, and `wm`.
- C interface: `strace_printf`.
- Formatting helpers: `getfunc` extracts a function name prefix, `mypid` formats Cygwin or Windows pid, and `strace_buf_guard` serializes access to a heap trace buffer.
- `ta[]` maps Windows message constants to names for `_STRACE_WM` output.

## Control flow
`activate` checks debugger presence and sends an activation marker through `OutputDebugString`; if tracing becomes active it prints program, pid, OS, and header lines. `dll_info` prints app/DLL version metadata when active. `microseconds` establishes a monotonic process-start baseline and returns elapsed microseconds.

`vsprntf` constructs a trace prefix containing elapsed time, thread name, program short name, pid, exec marker, and optional function name, then appends the caller message via `__small_vsprintf`. It normalizes trailing newline/backspace behavior so callers can continue or terminate trace lines. `vprntf` locks the shared buffer, formats, optionally writes system-category messages to stderr/console, sends active trace messages through `write`, and restores `GetLastError`. `write` constructs the `cYg` protocol string consumed by the tracing debugger.

## Dependencies
The file depends on `smallprint` formatting, Cygwin process state (`myself`, `program_invocation_short_name`, `global_progname`), cygwin version structures, Windows debugging APIs, handle/file APIs, clock support, thread-name helpers, and runtime flags such as `execing`.

## Integration points
All `syscall_printf`, `debug_printf`, `system_printf`, and related macros ultimately feed this tracing infrastructure when enabled. Spawn/exec uses `write_childpid` to tell the tracer about child Windows pids. Window-message tracing uses `wm`.

## Risks
Tracing must not perturb errno or `GetLastError`, especially in failure paths. The shared buffer is fixed at `NT_MAX_PATH` and guarded by explicit boundary checks. Output protocol strings are externally consumed, so changing prefixes or activation markers can break strace tooling. System-category messages intentionally write to stderr and possibly console, which can have side effects if used too broadly.

## Test/build signals
Tests should verify tracing activation under a debugger, line formatting, no-newline continuation behavior, child pid reporting, system-category stderr output, `GetLastError` preservation, and Windows message name formatting. Build signals include `NOSTRACE` conditional compilation and successful references from tracing macros across the runtime.
