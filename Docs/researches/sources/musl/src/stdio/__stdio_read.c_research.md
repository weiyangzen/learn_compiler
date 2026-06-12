# Research: sources/musl/src/stdio/__stdio_read.c

## Purpose

performs buffered read refill using readv/read while maintaining FILE read pointers and EOF/error flags.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `__stdio_read()`.

Kernel-facing API names referenced in the implementation include: `SYS_readv`, `SYS_read`.

## Control Flow

The implementation manipulates FILE internals directly: it locks when required, checks mode/flag state, moves read/write buffer pointers, calls stream callbacks or syscalls, and records EOF/error state. Allocation-backed streams also grow or release buffers on close/finalization.

## Dependencies

Included headers: `"stdio_impl.h"`, `<sys/uio.h>`.

Runtime/library helpers referenced include: `syscall`.

Kernel ABI dependencies include: `SYS_readv`, `SYS_read`.

## Integration Points

Symbols such as `__stdio_read` integrate this file with musl FILE internals, public stdio entry points, formatter/scanner cores, and process-exit flushing paths.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

- FILE flags and buffer pointers have tightly coupled invariants; changing one path can break mixed read/write streams, locking, or exit-time flushing.

## Test/Build Signals

- Build signal: `sources/musl/src/stdio/__stdio_read.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: stdio tests cover buffered/unbuffered I/O, EOF/error flags, locking, format/scan edge cases, memory streams, pipes, temporary files, and mixed read/write transitions.
