# Research: sources/newlib-cygwin/libgloss/mips/uhi/yamon_exit.c

## Purpose
Implements a weak YAMON-backed `__exit` routine.

## Important APIs/Data Structures
Exports weak `__exit(int exit_code)`. Uses `yamon_syscalls.h` constants such as `__YAMON_EXIT` and includes UHI syscall definitions for shared conventions.

## Control Flow
The routine invokes the YAMON exit vector/syscall with the exit code and handles monitor return/error behavior if control comes back.

## Dependencies
Includes `<stdint.h>`, `<errno.h>`, `"yamon_syscalls.h"`, `<mips/uhi_syscalls.h>`, and `<mips/hal.h>`.

## Integration Points
Used when linking YAMON monitor support, while weak linkage lets another exit implementation override it.

## Risks
Exit behavior depends on monitor vector availability. As a weak symbol, link order can change which exit path is used.

## Test/Build Signals
Run a program that exits with a nonzero status under YAMON and verify monitor behavior; inspect link maps when multiple `__exit` providers exist.
