# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/sys/ucontext.h

## Purpose
Defines or implements MIPS Linux user-context state used by `getcontext`, `setcontext`, `makecontext`, `and swapcontext`.

## Important APIs/Data Structures
The important surface includes macros/constants `_SYS_UCONTEXT_H`, `NGREG`, `NFPREG; typedefs greg_t`, `gregset_t`, `fp_fregs`, `mcontext_t`, `ucontext_t; structures fpregset`, `ucontext`.

## Control Flow
Consumers include this header, then preprocessor guards expose architecture constants, typedefs, structs, and inline macros without runtime control flow. It is reached through `<features.h>`, `<sgidefs.h>`, `<signal.h>`, `<bits/sigcontext.h>`.

## Dependencies
direct includes `<features.h>`, `<sgidefs.h>`, `<signal.h>`, `<bits/sigcontext.h>; the mips` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated as an installed `<sys/...>` header and as shared ABI vocabulary for libc, debuggers, signal handling, or procfs consumers.

## Risks
ABI drift against Linux kernel headers or compiler target definitions can change structure layout, constants, or register naming visible to applications.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
