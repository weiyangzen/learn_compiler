# Research: sources/newlib-cygwin/libgloss/mips/uhi/yamon_fstat.c

## Purpose
Implements `fstat` for the YAMON-backed runtime and translates monitor metadata into `struct stat`.

## Important APIs/Data Structures
Exports `fstat(int file, struct stat *sbuf)`. Uses `struct uhi_stat` from `uhi_stat.h`, compile-time layout checks, and monitor/UHI return conventions.

## Control Flow
The function asks the monitor for file status, handles error and errno propagation, and fills the caller's `struct stat` from the UHI/YAMON metadata structure.

## Dependencies
Includes standard stat/type headers, `<unistd.h>`, `<stddef.h>`, `<mips/uhi_syscalls.h>`, `<mips/hal.h>`, and `"uhi_stat.h"`.

## Integration Points
Works with YAMON `read`, `write`, and `close` wrappers to provide file metadata to newlib.

## Risks
YAMON may expose limited file metadata. ABI-specific `struct stat` layout remains the main compatibility risk.

## Test/Build Signals
Run `fstat` under YAMON for standard streams and file descriptors, checking mode, size, and errno on invalid handles.
