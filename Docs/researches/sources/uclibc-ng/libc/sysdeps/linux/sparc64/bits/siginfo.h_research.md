# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/bits/siginfo.h

## Purpose
Provides SPARC64 libc internal `<bits/siginfo.h>` ABI definitions that back public headers while matching Linux/SPARC64 kernel values and uClibc type conventions.

## Important APIs/Data Structures
Key macros/constants: `__have_sigval_t=1`, `__have_siginfo_t=1`, `__SI_MAX_SIZE=128`, `__SI_PAD_SIZE=((__SI_MAX_SIZE`, `SI_ASYNCNL=SI_ASYNCNL`, `SI_TKILL=SI_TKILL`, `SI_SIGIO=SI_SIGIO`, `SI_ASYNCIO=SI_ASYNCIO`, `SI_MESGQ=SI_MESGQ`, `SI_TIMER=SI_TIMER`, `SI_QUEUE=SI_QUEUE`, `SI_USER=SI_USER. Data structures/types include union`, `siginfo`, `sigevent`.

## Control Flow
There is no runtime control flow in this header. Compile-time consumers include the constants, typedefs, structures, or inline assembly macros and rely on their binary layout matching the SPARC ABI.

## Dependencies
Has no explicit include dependency beyond the enclosing uClibc build rules and assembler/compiler defaults.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<signal.h>`, `<sys/stat.h>`, `<sys/types.h>`, or syscall wrappers; applications should not include it directly unless the guard permits it.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Public binary layouts must stay synchronized with Linux/SPARC64 kernel UAPI and uClibc feature-test visibility rules.

## Test/Build Signals
Compile representative public headers that include this bits/sys header under the relevant feature-test macros. ABI checks should compare structure sizes, offsets, constants, and syscall flag values against kernel headers for SPARC64/SPARC.
