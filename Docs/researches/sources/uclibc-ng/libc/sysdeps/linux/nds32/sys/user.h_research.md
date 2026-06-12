# Research: sources/uclibc-ng/libc/sysdeps/linux/nds32/sys/user.h

## Purpose
Publishes NDS32 Linux ABI definitions for debugger, procfs, assembly, or register-facing libc headers.

## Important APIs/Data Structures
The important surface includes macros/constants `_SYS_USER_H`, `NBPG`, `UPAGES`, `HOST_TEXT_START_ADDR`, `HOST_DATA_START_ADDR`, `HOST_STACK_END_ADDR; structures user_fpregs`, `fp_reg`, `user_regs`, `user`.

## Control Flow
Consumers include this header, then preprocessor guards expose architecture constants, typedefs, structs, and inline macros without runtime control flow. It is reached through `<bits/uClibc_page.h>`.

## Dependencies
direct includes `<bits/uClibc_page.h>`; the `nds32` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated as an installed `<sys/...>` header and as shared ABI vocabulary for libc, debuggers, signal handling, or procfs consumers.

## Risks
ABI drift against Linux kernel headers or compiler target definitions can change structure layout, constants, or register naming visible to applications. Compile-time constants here affect binary compatibility and must match the target kernel and toolchain.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
