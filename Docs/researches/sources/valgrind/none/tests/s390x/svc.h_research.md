# Research: sources/valgrind/none/tests/s390x/svc.h

## Purpose
Defines thin inline wrappers for issuing Linux s390x system calls with the `svc 0` instruction and arguments placed in the architected registers.

## Important APIs/Data Structures
Functions `svc0` through `svc5` bind the syscall number to r1, return value to r2, and arguments to r2..r6 as needed. Each wrapper marks `cc` and `memory` clobbers.

## Control Flow
There is no control flow beyond each wrapper issuing one `svc 0` and returning the result. Callers choose the syscall number and argument count.

## Dependencies
Includes `<asm/unistd.h>` and `<sys/syscall.h>`. Requires s390x register-variable syntax and inline assembly.

## Integration Points
Used by `test.h` and syscall-oriented s390x tests such as `test_fork.c` to avoid libc wrappers and exercise Valgrind's syscall path directly.

## Risks
The wrappers are Linux/s390x-specific and bypass libc error handling. Register constraints must match the kernel ABI; using the wrong wrapper arity can pass stale registers.

## Test/Build Signals
Build success confirms target headers and s390x inline assembly support. Runtime behavior is observed through caller tests, not this header alone.
