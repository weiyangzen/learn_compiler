# Research: sources/musl/compat/time32/pthread_timedjoin_np_time32.c

## Purpose
This compatibility source implements the legacy `pthread_timedjoin_np_time32` symbol or helper for applications linked against 32-bit time ABIs. It converts 32-bit time arguments/results to native musl types, delegates to the corresponding time64 or regular libc operation, and converts results back where needed.

## Important APIs/Data Structures
- Includes: `time32.h`, `time.h`, `pthread.h`.
- Macros/constants: `_GNU_SOURCE`.
- Struct references/definitions: `timespec32`, `timespec`.
- Functions or prototypes: `__pthread_timedjoin_np_time32`, `pthread_timedjoin_np`.

## Control Flow
- The wrapper receives legacy 32-bit-time arguments using the public symbol name selected by `time32.h` or weak aliasing.
- It copies fields into native `time_t`/`timespec`/`timeval` storage, calls the native musl function or syscall wrapper, then stores narrowed 32-bit results back when applicable.
- Error returns are generally propagated unchanged; overflow or range-sensitive conversions are the main branch points in these wrappers.

## Dependencies
- Direct include dependencies are `time32.h`, `time.h`, `pthread.h`.
- It depends on `time32.h` declarations and native musl time/stat/socket/thread entry points for the actual operation.

## Integration Points
- Linked into compatibility builds so old 32-bit-time symbol names continue to resolve while the rest of libc uses native time64 internals.

## Risks
- Narrowing native time values back to 32-bit fields can overflow near the 2038 boundary or for negative timestamps if range checks are incomplete.
- Wrapper signatures must keep exported symbol names and errno behavior identical to the legacy ABI.

## Additional Notes
- The local scan found 1 distinct macro names; this is a strong indication the file is ABI/namespace sensitive.
- The local scan found callable/prototype names such as `__pthread_timedjoin_np_time32`, `pthread_timedjoin_np`, which are the main review anchors.
- Structure names referenced here include `timespec32`, `timespec`; layout-sensitive consumers should be checked before changing fields.
- Conversion-sensitive types appearing in this wrapper: `timespec32`.

## Test/Build Signals
- Build signal: compile with time32 compatibility enabled and confirm the intended legacy symbol is emitted.
- Runtime signal: exercise the wrapper with representative pre-epoch, current, and boundary timestamps plus null-pointer/error cases matching the underlying API.
