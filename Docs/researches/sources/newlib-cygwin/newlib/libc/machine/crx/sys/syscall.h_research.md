# Research: sources/newlib-cygwin/newlib/libc/machine/crx/sys/syscall.h

## Purpose
Defines CRX debugger-host service codes and a helper macro to invoke them.

## Important APIs/Data Structures
Important macros are `SVC_OPEN`, `SVC_CLOSE`, `SVC_READ`, `SVC_WRITE`, `SVC_LSEEK`, `SVC_GETENV`, `SVC_TIME`, `SVC_EOP`, trap service constants, `STRINGIFY`, and `HOST_SERVICE(service)`.

## Control Flow
`HOST_SERVICE` emits assembly to load the service number into `r0`, execute the breakpoint exception, and emit a sentinel halfword.

## Dependencies
Depends on `<sys/asm.h>` for `_excp_` and on the CRX debug monitor ABI accepting the hard-coded service numbers.

## Integration Points
Used by CRX virtual I/O, startup/end, and trap-handler code to communicate with the host/debugger.

## Risks
Risks are service-code drift, register convention mismatch, and inline assembly portability.

## Test/Build Signals
Build syscall users and run host-service smoke tests for file I/O, getenv, time, and program termination.
