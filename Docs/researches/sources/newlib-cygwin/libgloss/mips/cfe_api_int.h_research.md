# Research: sources/newlib-cygwin/libgloss/mips/cfe_api_int.h

## Purpose
Internal CFE IOCB contract header. It defines command numbers and packed-style C structures used by `cfe_api.c` to communicate with CFE firmware.

## Important APIs/data structures
Defines command codes such as `CFE_CMD_FW_GETINFO`, `CFE_CMD_DEV_READ`, and `CFE_CMD_ENV_GET`. Defines 64-bit transport types `cfe_xuint_t`, `cfe_xint_t`, and `cfe_xptr_t`, parameter structures for buffers, input status, environment, CPU control, time, exit status, memory info, firmware info, and the top-level `cfe_xiocb_t`.

## Control flow
There is no runtime control flow; the file is a structure and constant contract. The parameter union selected by `xiocb_fcode` is filled by wrapper routines before dispatch.

## Dependencies
Depends on integer types from `cfe_api.h` inclusion order.

## Integration points
Private to CFE API implementation. Firmware and wrappers must agree on field sizes and function codes.

## Risks
Any layout or type-size mismatch corrupts firmware calls. `buf_devflags` aliases `buf_ioctlcmd`, so callers must understand that returned device flags reuse the IOCTL command field.

## Test/build signals
Compilation should catch missing fixed-width types. Runtime validation requires successful device open/read/write and memory enumeration across 32-bit and 64-bit ABIs.
