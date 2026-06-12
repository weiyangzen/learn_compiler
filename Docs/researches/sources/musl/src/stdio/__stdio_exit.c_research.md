# Research: sources/musl/src/stdio/__stdio_exit.c

## Purpose

Provides stdio support code for `__stdio_exit`, participating in FILE object state, buffering, or stream lifecycle management.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `close_file()`, `__stdio_exit()`, `__stdin_used()`, `__stdout_used()`, `__stderr_used()`, `__stdio_exit_needed()`.

## Control Flow

The implementation manipulates FILE internals directly: it locks when required, checks mode/flag state, moves read/write buffer pointers, calls stream callbacks or syscalls, and records EOF/error state. Allocation-backed streams also grow or release buffers on close/finalization.

## Dependencies

Included headers: `"stdio_impl.h"`.

Runtime/library helpers referenced include: `write`.

Behavior depends on weak aliases for public or compatibility symbols, stdio or internal locking.

## Integration Points

Symbols such as `close_file`, `__stdio_exit`, `__stdin_used`, `__stdout_used`, `__stderr_used` integrate this file with musl FILE internals, public stdio entry points, formatter/scanner cores, and process-exit flushing paths.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- FILE flags and buffer pointers have tightly coupled invariants; changing one path can break mixed read/write streams, locking, or exit-time flushing.

## Test/Build Signals

- Build signal: `sources/musl/src/stdio/__stdio_exit.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: stdio tests cover buffered/unbuffered I/O, EOF/error flags, locking, format/scan edge cases, memory streams, pipes, temporary files, and mixed read/write transitions.
