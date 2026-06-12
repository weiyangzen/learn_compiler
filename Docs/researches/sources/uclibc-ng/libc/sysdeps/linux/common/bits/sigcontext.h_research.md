# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/sigcontext.h

## Purpose
Provides the common signal-context include slot; real machine context details are architecture-specific.

## Important APIs/Data Structures
No portable `struct sigcontext` body is defined in this common file.

## Control Flow
Included from signal/ucontext-related headers and relies on target overrides for actual register layouts.

## Dependencies
Depends on architecture signal ABI headers.

## Integration Points
Supports signal handler context access and low-level unwinding/debugging code.

## Risks
Signal context layouts are ABI-critical and cannot be generalized safely.

## Test/Build Signals
Architecture signal tests should compile handlers that inspect context only where the target defines it.

