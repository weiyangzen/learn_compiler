# Research: sources/newlib-cygwin/winsup/cygwin/DevDocs/how-to-debug-cygwin.txt

## Purpose
This developer note is a practical guide for debugging Cygwin and Cygwin-based program crashes, especially stack dumps, early startup failures, heap corruption, and strace-related behavior.

## Important APIs/Data Structures
The document names configure options `--enable-debugging` and `--enable-malloc-debugging`, environment variables `CYGWIN_TESTING`, `CYGWIN`, `CYGWIN_SLEEP`, and `CYGWIN_DEBUG`, `error_start`, `gdb`, `strace`, `debug_printf`, `small_printf`, `dll_crt0_1`, and `strace._active`.

## Control Flow
The suggested workflow is to build Cygwin and the target program with debug information, create an isolated debugging directory with a known-good `cygwin1.dll` and `gdb.exe`, use `error_start` for JIT attach, use `CYGWIN_SLEEP` or `CYGWIN_DEBUG` for early startup attach, and use `strace` or manual printf instrumentation to narrow issues. For strace-only crashes, the guide suggests starting in GDB, loading `cygwin1`, breaking in `dll_crt0_1`, enabling `strace._active`, and continuing until the faulty trace printf crashes.

## Dependencies
The workflows depend on a debuggable Cygwin build, GDB, strace, Windows command wrappers, environment variables recognized by debug-enabled Cygwin, and knowledge of Cygwin startup internals.

## Integration Points
The note bridges developer tooling with runtime features in startup, error handling, tracing, malloc debugging, and `smallprint.cc` formatting.

## Risks
Some debugging features require `--enable-debugging` and are unavailable in normal builds. Strace can perturb timing and hide race conditions; buffered/masked strace can reduce but not eliminate that. Malloc debugging is extremely slow.

## Test/Build Signals
Signals include successful debug builds, JIT debugger launch via `error_start`, early attach using sleep/debug variables, useful strace logs, heap-checking builds catching corruption, and direct `small_printf` output.
