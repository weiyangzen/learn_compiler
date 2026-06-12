# Research: sources/uclibc-ng/ldso/ldso/arc/resolve.S

## Purpose
Provides ARC assembly trampoline `_dl_linux_resolve` for lazy PLT binding.

## Important APIs/Data Structures
Defines `SAVE_CALLER_SAVED` and `RESTORE_CALLER_SAVED_BUT_R0` macros and the `_dl_linux_resolve` entry.

## Control Flow
The trampoline saves caller-saved argument registers and `blink`, passes module pointer `r11` and PLT PC `r12` into `_dl_linux_resolver`, restores registers except the resolved return address in `r0`, and jumps to the resolved function.

## Dependencies
Depends on `<asm.h>`, `<sysdep.h>`, `<sys/syscall.h>`, `ARC calling convention`, `and _dl_linux_resolver in elfinterp.c`.

## Integration Points
Referenced by `INIT_GOT` in ARC `dl-sysdep.h` as the PLT resolver entry.

## Risks
Register preservation is central to preserving the original function call. The resolver calling convention is ARC-specific and must remain aligned with PLT setup.

## Test/Build Signals
Lazy binding tests with functions using multiple arguments should validate register restoration and correct GOT patching on ARC.
