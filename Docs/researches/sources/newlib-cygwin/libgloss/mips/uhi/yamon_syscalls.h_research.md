# Research: sources/newlib-cygwin/libgloss/mips/uhi/yamon_syscalls.h

## Purpose
Defines YAMON monitor vector-table indices used by the YAMON-backed syscall wrappers.

## Important APIs/Data Structures
Defines `__YAMON_PRINT_COUNT` as `0x01`, `__YAMON_GETCHAR` as `0x14`, and `__YAMON_EXIT` as `0x08`. Comments identify their byte offsets in the vector table.

## Control Flow
No runtime logic; the constants are used as array indices by C wrappers.

## Dependencies
No includes. Depends on YAMON's vector table layout.

## Integration Points
Included by `yamon_exit.c`, `yamon_read.c`, and `yamon_write.c`.

## Risks
If a YAMON version uses a different vector table, wrappers jump to the wrong service. There are no include guards.

## Test/Build Signals
Compile YAMON wrappers and test print, getchar, and exit against the target monitor.
