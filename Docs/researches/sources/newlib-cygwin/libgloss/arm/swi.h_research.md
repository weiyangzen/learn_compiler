# Research: sources/newlib-cygwin/libgloss/arm/swi.h

## Purpose
This header centralizes ARM monitor SWI constants and semihosting helper definitions for libgloss ARM startup and syscall code.

## Important APIs/Data Structures
It defines Demon/RDP SWI numbers such as `SWI_Write`, `SWI_Read`, `SWI_GetEnv`, and `SWI_Exit`; Angel/RDI SWI immediates; `AngelSWI_Reason_*` reason codes; ADP stop codes; semihosting feature magic constants; and extension bit numbers. For C RDI builds it declares `_get_semihosting_exts`, `_has_ext_exit_extended`, `_has_ext_stdout_stderr`, and defines inline `do_AngelSWI`.

## Control Flow
There is no standalone runtime flow except `do_AngelSWI`, which loads reason and argument registers, executes the configured semihosting instruction (`swi`, `bkpt`, or encoded `hlt`), and returns `r0`.

## Dependencies
It includes `arm.h` and `<_ansi.h>`. Instruction selection depends on macros such as `SEMIHOST_V2`, `SEMIHOST_V2_MIXED_MODE`, `THUMB_VXM`, `__thumb__`, and `ARM_RDI_MONITOR`.

## Integration Points
`crt0.S`, `syscalls.c`, `trap.S`, and `libcfunc.c` consume this header. It is the contract between libgloss code and debug monitors implementing RDP/RDI semihosting.

## Risks
Incorrect semihosting mode macros produce the wrong trap instruction or immediate. The inline helper declares broad clobbers, but monitor implementations may still violate assumptions. Mixing semihosting versions can break exit, stdout/stderr, or feature probing.

## Test/Build Signals
Preprocessor/assembly tests should cover classic SVC, Thumb BKPT, and semihosting v2 mixed-mode paths. Runtime monitor tests should validate `SYS_HEAPINFO`, console I/O, errno, and exit reporting.
