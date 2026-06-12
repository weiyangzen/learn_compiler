# Research: sources/newlib-cygwin/libgloss/mips/cfe_api.c

## Purpose
C wrapper layer for Broadcom CFE IOCB firmware calls. It builds `cfe_xiocb_t` packets for device, environment, firmware, CPU, memory, cache, and time operations and dispatches them through the CFE entrypoint.

## Important APIs/data structures
Exports `cfe_init`, `cfe_iocb_dispatch`, `cfe_close`, `cfe_cpu_start/stop`, `cfe_enumenv`, `cfe_enummem`, `cfe_exit`, `cfe_flushcache`, `cfe_get*`, `cfe_open`, `cfe_read*`, `cfe_setenv`, `cfe_write*`, and optional `cfe_strlen`. Core data is `cfe_xiocb_t` and its parameter union from `cfe_api_int.h`.

## Control flow
`cfe_init` stores the firmware handle and dispatch function. Each API zeroes status fields, fills function code, handle, flags, parameter size, and parameter union, calls `cfe_iocb_dispatch`, then returns either status or a result copied out of the IOCB.

## Dependencies
Depends on `cfe_api.h`, `cfe_api_int.h`, `stdint.h`, and pointer conversion through `intptr_t`.

## Integration points
Used by `cfe.c`, `cfe_mem.c`, and applications linked against the CFE support library.

## Risks
The ABI comment is important: handles and IOCB pointers must be passed in one register. Pointer truncation or wrong integer model breaks firmware calls. Some functions assume output pointers are non-null after successful status.

## Test/build signals
Compile-time API selection is controlled by `CFE_API_*` macros. Runtime tests should exercise console I/O, memory enumeration, environment access, and error return propagation.
