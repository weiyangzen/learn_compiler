# Research: sources/uclibc-ng/libc/sysdeps/linux/ia64/sysdep.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/ia64/sysdep.h` defines assembly and syscall helper macros used by this architecture sysdeps directory for the `ia64` Linux uClibc port. The file has 172 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Exported or assembler-visible symbols/macros include `#define ENTRY(name)`, `.global C_SYMBOL_NAME(name);`, `.global C_SYMBOL_NAME(name);`, `.global name;`, `ENTRY(name)`, `ENTRY(name)`, `ENTRY(name). Important preprocessor definitions include _LINUX_IA64_SYSDEP_H`, `ASM_UNW_PRLG_RP`, `ASM_UNW_PRLG_PFS`, `ASM_UNW_PRLG_PSP`, `ASM_UNW_PRLG_PR`, `ASM_UNW_PRLG_GRSAVE`, `C_LABEL`, `C_LABEL`, `ENTRY`, `HIDDEN_ENTRY`, `LEAF`, `END`, `SYSCALL_ERROR_LABEL`, `PSEUDO`, `DO_CALL_VIA_BREAK`, `PSEUDO_END`, `PSEUDO_NOERRNO`, `PSEUDO_END_NOERRNO. The file directly includes or imports #include <common/sysdep.h>`, `#include <features.h>`, `#include <asm/unistd.h>`.

## Control Flow

Preprocessor expansion supplies entry/end/pseudo wrappers, syscall-number mapping, visibility annotations, and error handling branches for assembly sources.

## Dependencies

Direct dependencies are `#include <common/sysdep.h>`, `#include <features.h>`, `#include <asm/unistd.h>. It also depends on the ia64 Linux kernel ABI`, `the uClibc generic headers/rules that include this arch fragment`, `and the compiler/assembler understanding of ia64` register names and calling conventions.

## Integration Points

This source is selected by the `ia64` sysdeps build and integrates with generic uClibc entry points, aliases, hidden visibility macros, errno handling, and Linux syscall numbers.

## Risks

The main risk is architecture ABI drift between this file, the Linux kernel headers, and the generic uClibc code that assumes these definitions.

## Test and Build Signals

Build signal: configure uClibc for `ia64` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked.
