# Research: sources/valgrind/none/tests/x86-solaris/syscalls.c

## Purpose
Checks that all supported Solaris/x86 syscall instruction forms are recognized by Valgrind.

## Important APIs/Data Structures
`SYSCALL` inline-assembly macro, `SYS_getpid`, `T_GETHRTIME`, `int $0x91`, `syscall`, `sysenter`, Linux-style `int $0x80`/`0x81`/`0x82`, and `int $0xd2` fasttrap are central.

## Control Flow
`main` obtains a reference pid through the normal Solaris interrupt, repeats getpid through alternate syscall instructions and compares results, then invokes the high-resolution-time fasttrap.

## Dependencies
Depends on Solaris x86 syscall ABI and trap numbers.

## Integration Points
Integrates with Valgrind guest instruction decoding and syscall dispatch on Solaris/x86.

## Risks
The source notes it is not expected to run natively. SYSENTER return-address setup is manual and exact.

## Test/Build Signals
Expected output is empty unless pid values differ, with exit 0 under Valgrind.
