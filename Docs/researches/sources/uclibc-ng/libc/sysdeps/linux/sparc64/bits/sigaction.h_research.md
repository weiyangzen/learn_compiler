# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/bits/sigaction.h

## Purpose
Provides SPARC64 libc internal `<bits/sigaction.h>` ABI definitions that back public headers while matching Linux/SPARC64 kernel values and uClibc type conventions.

## Important APIs/Data Structures
Key macros/constants: `SA_NOCLDSTOP=0x00000008`, `SA_NOCLDWAIT=0x00000100`, `SA_SIGINFO=0x00000200`, `SA_ONSTACK=0x00000001`, `SA_RESTART=0x00000002`, `SA_INTERRUPT=0x00000010`, `SA_NOMASK=0x00000020`, `SA_ONESHOT=0x00000004`, `SA_NODEFER=SA_NOMASK`, `SA_RESETHAND=SA_ONESHOT`, `SA_STACK=SA_ONSTACK`, `SIG_BLOCK=1. Data structures/types include sigaction`.

## Control Flow
There is no runtime control flow in this header. Compile-time consumers include the constants, typedefs, structures, or inline assembly macros and rely on their binary layout matching the SPARC ABI.

## Dependencies
Has no explicit include dependency beyond the enclosing uClibc build rules and assembler/compiler defaults.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<signal.h>`, `<sys/stat.h>`, `<sys/types.h>`, or syscall wrappers; applications should not include it directly unless the guard permits it.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Signal restorer addresses are security- and correctness-sensitive because the kernel resumes user execution through them. Public binary layouts must stay synchronized with Linux/SPARC64 kernel UAPI and uClibc feature-test visibility rules.

## Test/Build Signals
Compile representative public headers that include this bits/sys header under the relevant feature-test macros. ABI checks should compare structure sizes, offsets, constants, and syscall flag values against kernel headers for SPARC64/SPARC.
