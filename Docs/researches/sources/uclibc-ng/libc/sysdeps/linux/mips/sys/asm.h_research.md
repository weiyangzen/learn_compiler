# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/sys/asm.h

## Purpose
Publishes MIPS Linux ABI definitions for debugger, procfs, assembly, or register-facing libc headers.

## Important APIs/Data Structures
The important surface includes macros/constants `_SYS_ASM_H`, `__CAT(str1,str2)`, `CAT(str1,str2)`, `PTR`, `PTRSIZE`, `PTRLOG`, `CPRESTORE(register)`, `CPLOAD(register)`, `CPADD(register)`, `SETUP_GP`, `and 80 more; entry points or functions symbol`.

## Control Flow
Consumers include this header, then preprocessor guards expose architecture constants, typedefs, structs, and inline macros without runtime control flow. It is reached through `<sgidefs.h>`.

## Dependencies
direct includes `<sgidefs.h>`; the `mips` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated as an installed `<sys/...>` header and as shared ABI vocabulary for libc, debuggers, signal handling, or procfs consumers.

## Risks
ABI drift against Linux kernel headers or compiler target definitions can change structure layout, constants, or register naming visible to applications.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
