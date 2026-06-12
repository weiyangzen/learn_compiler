# Research: sources/uclibc-ng/ldso/ldso/arm/aeabi_read_tp.S

## Purpose
Implements the ARM EABI thread-pointer helper `__aeabi_read_tp` for native-thread builds.

## Important APIs/Data Structures
Defines `__aeabi_read_tp`, exported from libc in normal builds and hidden in non-libc copies. No C data structures are defined.

## Control Flow
When `__UCLIBC_HAS_THREADS_NATIVE__` is enabled, the helper either uses a Thumb `svc #0` call with syscall number `0x0f0006` or, in ARM ISA mode, branches to the kernel helper page address derived from `0xffff0fff - 31`.

## Dependencies
Depends on `features.h`, `sysdep.h`, ARM ISA mode macros, and the Linux ARM kernel helper ABI.

## Integration Points
Used by GCC-generated code under `-mtp=soft` and by libc/libpthread/librt/ldso private copies where needed for TLS access.

## Risks
The helper is architecture-ABI-specific and clobber behavior matters for compiler-generated TLS sequences. Incorrect visibility can expose or hide the symbol in the wrong library.

## Test/Build Signals
ARM native-thread builds using soft thread pointer access should link successfully. Runtime TLS tests should validate thread-local reads from libc and loader contexts.
