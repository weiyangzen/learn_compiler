# Research: sources/newlib-cygwin/newlib/libc/xdr/xdr_private.h

## Purpose
Header for the portable RPC XDR library, defining constants, types, and prototypes consumed by neighboring source files.

## Important APIs/Data Structures
Macros/constants: `_XDR_PRIVATE_H`, `__VALIST`, `__VALIST`, `xdr_htonl`. Types/structs: none detected.

## Control Flow
Preprocessor guards expose definitions to consumers. It declares/defines macros `_XDR_PRIVATE_H`, `__VALIST`, `__VALIST`, `xdr_htonl` and structures none detected; no runtime control flow is present.

## Dependencies
headers `<_ansi.h>`, `<stdarg.h>`, `<stdint.h>`, `<sys/param.h>`, `<sys/types.h>`, `<machine/endian.h>`; RPC `<rpc/xdr.h>` stream operation table and `xdr_private.h` helpers.

## Integration Points
Integrated into the RPC/XDR library; callers use the exported `xdr_*` routines with an `XDR` stream backend.

## Risks
ABI drift is the main risk. Changing constants, struct layout, or guard names can break binary compatibility with assembly wrappers, kernel records, or application code.

## Test/Build Signals
Build signal: compile consumers for the target and check that struct sizes, macro values, and prototypes match the target ABI. Runtime coverage comes through APIs that include this header. Source footprint: 78 lines in the listed source file.
