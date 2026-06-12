# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/__syscall_error.c

## Purpose

Central C helper for syscall wrappers that need to convert a negative kernel errno return into libc `errno` and `-1`.

## Important APIs/Data Structures

Defines hidden `long __syscall_error(int err_no)`. It calls `__set_errno(-err_no)` and returns `-1`.

## Control Flow

The function is entered from syscall stubs after they detect a Linux error-range return. It stores the positive errno and immediately returns the standard libc failure value.

## Dependencies

Depends on `<errno.h>`, `<features.h>`, and uClibc errno storage semantics.

## Integration Points

Integrates with assembly syscall wrappers that branch or call into a shared error slow path instead of inlining errno setup.

## Risks

Passing an already-positive errno would store the wrong value, so callers must preserve the convention that kernel errors arrive as negative integers.

## Test/Build Signals

Build signal is hidden symbol availability for Xtensa syscall objects. Runtime signal is syscall wrappers returning `-1` with correct `errno` values on forced failures.
