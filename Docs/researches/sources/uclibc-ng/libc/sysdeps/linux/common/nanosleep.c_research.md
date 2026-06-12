# Research: sources/uclibc-ng/libc/sysdeps/linux/common/nanosleep.c
## Purpose
Implements uClibc support code for high-resolution sleep.

## Important APIs/Data Structures
The exported symbols are ordinary C functions or weak hooks rather than simple `_syscallN` macro expansions.
Notable symbols/macros detected in this file:
- `_NC`
- `timespec`

## Control Flow
Runtime flow is limited helper logic in this file, with feature guards deciding whether code is compiled and any exported function delegating to adjacent libc/kernel interfaces.

## Dependencies
- `sys/syscall.h`
- `time.h`
- `cancel.h`
- uClibc hidden symbol/alias machinery

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.
- Error mapping must preserve libc conventions: kernel failures become `-1` with `errno`, while successful zero/positive returns remain untouched.
- Threaded builds depend on weak pthread and cancellation behavior staying consistent with no-thread builds.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
