# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/__syscall_error.c

## Purpose

`__syscall_error.c` provides the x86_64 helper used by assembly syscall stubs to translate kernel error returns into libc `errno` plus a `-1` result.

## Important APIs and Data Structures

Visible declarations include macros none detected, types or tagged layouts none detected, functions `__syscall_error`, `and assembly/public labels none detected. Direct include inputs are errno.h`, `features.h`.

## Control Flow

Assembly stubs branch here after detecting a syscall error. The helper stores the positive errno value through libc errno machinery and returns the canonical failing result expected by C callers.

## Dependencies

The C implementation depends on local includes `errno.h`, `features.h`, the x86_64 syscall ABI, libc errno and alias/visibility helpers, and any public structures whose offsets are consumed by assembly or the kernel.

## Integration Points

It is the shared error target for x86_64 syscall wrappers generated or written with local `sysdep.h` macros.

## Risks

The helper must agree with assembly on the register/value used to pass errno. Sign mistakes or alias visibility mistakes produce wrappers that look correct but report wrong errors to applications.

## Test and Build Signals

Useful signals are target compilation, symbol/alias inspection, and a small runtime exercise that covers success and error returns. For context routines, include stack switching and signal-mask checks; for syscall error paths, verify errno and return values.
