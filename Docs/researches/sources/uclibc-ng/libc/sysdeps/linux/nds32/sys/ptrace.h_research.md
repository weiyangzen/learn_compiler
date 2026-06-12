# Research: sources/uclibc-ng/libc/sysdeps/linux/nds32/sys/ptrace.h

## Purpose
Publishes NDS32 Linux ABI definitions for debugger, procfs, assembly, or register-facing libc headers.

## Important APIs/Data Structures
The important surface includes macros/constants `_SYS_PTRACE_H`, `PT_TRACE_ME`, `PT_READ_I`, `PT_READ_D`, `PT_READ_U`, `PT_WRITE_I`, `PT_WRITE_D`, `PT_WRITE_U`, `PT_CONTINUE`, `PT_KILL`, and 10 more.

## Control Flow
Consumers include this header, then preprocessor guards expose architecture constants, typedefs, structs, and inline macros without runtime control flow. It is reached through `<features.h>`.

## Dependencies
direct includes `<features.h>`; the `nds32` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated as an installed `<sys/...>` header and as shared ABI vocabulary for libc, debuggers, signal handling, or procfs consumers.

## Risks
ABI drift against Linux kernel headers or compiler target definitions can change structure layout, constants, or register naming visible to applications.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
