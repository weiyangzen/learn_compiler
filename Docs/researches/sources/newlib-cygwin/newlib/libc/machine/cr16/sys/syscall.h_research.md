# Research: sources/newlib-cygwin/newlib/libc/machine/cr16/sys/syscall.h

## Purpose
Defines CR16 virtual I/O, time, program-end, and trap service codes plus a helper macro for debugger-host services.

## Important APIs/Data Structures
Important macros include `SVC_OPEN`, `SVC_CLOSE`, `SVC_READ`, `SVC_WRITE`, `SVC_LSEEK`, `SVC_GETENV`, `SVC_TIME`, `SVC_EOP`, trap service codes, `STRINGIFY`, and `HOST_SERVICE(service)`.

## Control Flow
`HOST_SERVICE` emits inline assembly to place the service code in the expected register, raises the breakpoint exception, and emits a sentinel halfword.

## Dependencies
Depends on `<sys/asm.h>` for `_excp_` and on the CR16 debugger/monitor ABI recognizing the service codes and breakpoint convention.

## Integration Points
Used by CR16 low-level system-call shims, VIO functions, startup/end-of-program handling, and trap handlers.

## Risks
Hard-coded service numbers must match the host monitor. Inline assembly register assumptions and the sentinel `.short 0xFFFF` are target-contract sensitive.

## Test/Build Signals
Build by compiling CR16 syscall users. Runtime signals require debugger/monitor tests for open/read/write/getenv and trap service dispatch.
