# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/sysdep.h

## Purpose
Defines MIPS syscall assembly conventions, public entry macros, symbol sizing, and `PSEUDO` wrapper templates for Linux/uClibc.

## Important APIs/Data Structures
The important surface includes macros/constants `_LINUX_MIPS_SYSDEP_H`, `SYS_ify(syscall_name)`, `ENTRY(name)`, `END(function)`, `ret`, `PSEUDO_END(sym)`, `PSEUDO_NOERRNO(name`, `syscall_name`, `args)`, `PSEUDO_END_NOERRNO(sym)`, `ret_NOERRNO`, `PSEUDO_ERRVAL(name`, `syscall_name`, `args)`, `and 7 more; entry points or functions name; syscall references syscall_name`.

## Control Flow
Assembly wrappers expand `PSEUDO` to load `__NR_*` into `v0`, issue `syscall`, branch on `a3` to a nearby error trampoline, and otherwise fall through to the wrapper return sequence. PIC builds route errors through `t9` and the global pointer setup macros.

## Dependencies
direct includes `<sgidefs.h>`, `<common/sysdep.h>`, `<sys/regdef.h>; the mips` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated into libc symbol resolution through `name`, with weak or hidden aliases controlling public versus internal names where present.

## Risks
The macros encode ABI-specific register names, label syntax, and PIC behavior; small changes can silently affect many generated syscall wrappers.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
