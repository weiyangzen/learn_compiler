# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/riscv32/fork.c

## Purpose
Provides the riscv32 `ARCH_FORK` inline syscall sequence and includes the shared Linux NPTL fork implementation.

## Important APIs/Data Structures
Exposes/implements no standalone runtime symbol. Key macros/constants include `ARCH_FORK`.

## Control Flow
The architecture macro invokes the clone/fork syscall with the required flags/register convention, then the shared `../fork.c` code supplies the public fork flow and atfork integration.

## Dependencies
Includes `<sched.h>`, `<signal.h>`, `<sysdep.h>`, `<tls.h>`, `"../fork.c"`. Defines or overrides `ARCH_FORK`.

## Integration Points
Included into the architecture NPTL build to back public `fork` and coordinate with registered atfork handlers.

## Risks
Register conventions and clone flags are architecture-critical; mistakes break child/parent return paths or atfork handler behavior.

## Test/Build Signals
Runtime signals should cover handler order across fork, dlclose/unregister behavior, concurrent registration, no-MMU stubs, and child/parent return paths.
