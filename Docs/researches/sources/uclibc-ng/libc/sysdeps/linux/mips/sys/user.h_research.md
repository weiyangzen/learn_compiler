# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/sys/user.h

## Purpose
Publishes MIPS Linux ABI definitions for debugger, procfs, assembly, or register-facing libc headers.

## Important APIs/Data Structures
The important surface includes macros/constants `_SYS_USER_H`, `__ASM_MIPS_REG_H`, `EF_REG0`, `EF_REG1`, `EF_REG2`, `EF_REG3`, `EF_REG4`, `EF_REG5`, `EF_REG6`, `EF_REG7`, `and 35 more; structures user`.

## Control Flow
Consumers include this header, then preprocessor guards expose architecture constants, typedefs, structs, and inline macros without runtime control flow. It is reached through `<sgidefs.h>`, `<bits/uClibc_page.h>`.

## Dependencies
direct includes `<sgidefs.h>`, `<bits/uClibc_page.h>; the mips` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated as an installed `<sys/...>` header and as shared ABI vocabulary for libc, debuggers, signal handling, or procfs consumers.

## Risks
ABI drift against Linux kernel headers or compiler target definitions can change structure layout, constants, or register naming visible to applications. Compile-time constants here affect binary compatibility and must match the target kernel and toolchain.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
