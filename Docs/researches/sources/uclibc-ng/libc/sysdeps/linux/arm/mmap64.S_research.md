# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/mmap64.S

## Purpose
Implements ARM large-file `mmap64` using the `mmap2` syscall after validating and shifting the 64-bit file offset into page units.

## Important APIs / Data Structures
Key macros/constants: `_ERRNO_H`, `LOW_OFFSET`, `HIGH_OFFSET. Kernel syscall references: mmap2`.

## Control Flow
The wrapper rejects offsets whose low bits are not page-aligned, shifts the 64-bit offset into `mmap2` page units, marshals six syscall arguments, and returns through the normal errno path on kernel errors.

## Dependencies
Includes: `_lfs_64.h`, `bits/errno.h`, `sys/syscall.h`, `bits/arm_asm.h`, `bits/arm_bx.h. Depends on Linux syscall numbers/semantics for mmap2`.

## Integration Points
Integrated as an architecture-specific support file in the arm sysdeps directory; consumers rely on its macros or object code through libc build selection.

## Risks
The wrapper is thin over kernel ABI behavior, so argument width, stack alignment, and errno translation must be tested on the target architecture.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `arm` target build. Runtime signal: syscall wrapper tests should cover success, negative errno, and architecture-specific argument counts. No source-local test harness is present in the listed file.
