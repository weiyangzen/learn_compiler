# Research: sources/uclibc-ng/ldso/ldso/nds32/dl-syscalls.h

## Purpose
Provides NDS32-specific syscall header adjustments for ldso.

## Important APIs and Data Structures
Includes `sys/syscall.h`, declares `_dl_errno`, and defines `__set_errno(X)` to write loader-local errno.

## Control Flow
No standalone control flow exists. Syscall wrappers that use `__set_errno` will store errors into `_dl_errno`.

## Dependencies
Depends on NDS32 syscall definitions and the loader global `_dl_errno`.

## Integration Points
Used by the generic syscall wrapper layer when building the NDS32 dynamic loader.

## Risks
Incorrect errno plumbing can hide syscall failures during loading. The loader cannot rely on libc `errno` this early, so `_dl_errno` must be used consistently.

## Test and Build Signals
Build NDS32 ldso and exercise failing open/map/read paths to confirm errors are reported through loader diagnostics.
