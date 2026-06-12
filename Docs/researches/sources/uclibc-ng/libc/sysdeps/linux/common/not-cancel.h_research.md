# Research: sources/uclibc-ng/libc/sysdeps/linux/common/not-cancel.h
## Purpose
Defines non-cancellation syscall wrappers for internal code paths that must not act as pthread cancellation points.

## Important APIs/Data Structures
Key APIs are `open_not_cancel`, `close_not_cancel`, `read_not_cancel`, `write_not_cancel`, `waitpid_not_cancel`, and no-cancel variants selected by syscall availability.
Notable symbols/macros detected in this file:
- `timespec`
- `open_not_cancel`
- `open_not_cancel_2`
- `__openat_nocancel`
- `__openat64_nocancel`
- `openat_not_cancel`
- `openat_not_cancel_3`
- `openat64_not_cancel`
- `openat64_not_cancel_3`
- `close_not_cancel`
- `close_not_cancel_no_status`
- `read_not_cancel`

## Control Flow
The file is consumed by preprocessing: include guards and feature macros select which declarations or constants are visible for the active uClibc configuration. There is no runtime control flow; behavior changes at compile time through `#if` branches and included architecture/kernel headers.

## Dependencies
- `sys/types.h`
- `sysdep.h`
- `time.h`
- `unistd.h`
- `cancel.h`
- `fcntl.h`
- `unistd.h`
- kernel syscall numbers: `__NR_nanosleep`, `__NR_open`, `__NR_openat`, `__NR_pause`, `__NR_waitpid`

## Integration Points
- Included by public uClibc headers or adjacent internal implementation files; consumers generally should include the public wrapper header rather than this `bits/` file directly.
- Kernel integration is through `__NR_nanosleep`, `__NR_open`, `__NR_openat`, `__NR_pause`, `__NR_waitpid`.

## Risks
- ABI drift is the main risk: field order, type width, and macro values must match Linux/uClibc public contracts for every supported architecture.
- Feature-test and configuration branches can expose different layouts, so changes must be checked under large-file, time64, locale, wchar, and threading configurations as applicable.
- Threaded builds depend on weak pthread and cancellation behavior staying consistent with no-thread builds.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
