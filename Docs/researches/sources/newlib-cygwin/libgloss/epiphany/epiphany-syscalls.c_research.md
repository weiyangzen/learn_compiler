# Research: sources/newlib-cygwin/libgloss/epiphany/epiphany-syscalls.c

## Purpose
Provides epiphany libgloss runtime support for implements `__attribute__`; implements `asm_open`. The file is 271 lines and belongs to the `epiphany` libgloss area.

## Important APIs/data structures
- Exported or file-local C entry points: `__attribute__`, `asm_open`.
- Assembly/linker-visible labels: `default`.
- Included interfaces: `<errno.h>`, `"epiphany-syscalls.h"`, `"epiphany-config.h"`.
- Important macros/constants: `TRAP_write`, `TRAP_read`, `TRAP_open`, `TRAP_exit`, `TRAP_pass`, `TRAP_fail`, `TRAP_close`, `TRAP_other`, `HW_RESET`, `SW_EXCEPTION_IVT_N`, `PAGE_MISS_IVT_N`, `TIMER0_IVT_N`, `TIMER1_IVT_N`, `MESSAGE_IVT_N`, `DMA0_IVT_N`, `DMA1_IVT_N`, `WAND_IVT_N`, `USR_SOFT_IVT_N`.

## Control flow
- Epiphany wrappers are thin calls into trap helpers; the helpers bind arguments to fixed registers, execute a trap instruction, and copy the trap-reported error into `errno`.

## Dependencies
- Direct includes are `<errno.h>`, `"epiphany-syscalls.h"`, `"epiphany-config.h"`.
- Runtime/link dependencies: global `errno` and newlib error reporting, Epiphany trap helper declarations.

## Integration points
- Integrated as a epiphany support object alongside startup and syscall objects in the libgloss BSP library.
- Epiphany functions are placed in the `libgloss_epiphany` section, which lets linker scripts keep or arrange syscall stubs separately.

## Risks
- Error reporting must preserve newlib expectations for `errno`; returning host error codes directly would break callers.
- Simulator trap numbers and argument registers are external ABI contracts; mismatches show up only under the matching simulator/debugger.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.

## File-Specific Notes
- Notable implementation tokens are `asm_syscall`, `asm_open`, `asm_read`, `asm_write`, `asm_close`, `asm_exit`, `trap`, `errno`.
- Source comments identify the component as: Adapteva epiphany-core implementation of stdio support functions () simple include interface to EPIPHANY trap instruction.
