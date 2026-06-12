# Research: sources/uclibc-ng/libc/sysdeps/linux/common/makedev.c
## Purpose
Implements uClibc support code for device number composition/decomposition support.

## Important APIs/Data Structures
The exported symbols are ordinary C functions or weak hooks rather than simple `_syscallN` macro expansions.
Notable symbols/macros detected in this file:
- `gnu_dev_major`
- `gnu_dev_minor`
- `gnu_dev_makedev`

## Control Flow
Runtime flow is limited helper logic in this file, with feature guards deciding whether code is compiled and any exported function delegating to adjacent libc/kernel interfaces.

## Dependencies
- `endian.h`
- `sys/sysmacros.h`
- uClibc hidden symbol/alias machinery

## Integration Points
- Built into the Linux sysdeps portion of libc and exported or hidden according to the alias/visibility macros in the file.
- Symbol integration visible here: `libc_hidden_def(gnu_dev_major)`, `libc_hidden_def(gnu_dev_minor)`.

## Risks
- Kernel availability and architecture feature macros determine whether this wrapper builds or aliases to a fallback; missing syscall numbers can silently change behavior.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Runtime smoke tests should compare wrapper return values and errno behavior with Linux expectations on the target architecture.
