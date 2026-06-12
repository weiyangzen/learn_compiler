# Research: sources/uclibc-ng/libc/sysdeps/linux/nds32/sysdep.h

## Purpose
Documents NDS32 Linux-specific libc sysdeps behavior.

## Important APIs/Data Structures
The important surface includes macros/constants `_LINUX_NDS32_SYSDEP_H`, `ENTRY(name)`, `END(name)`, `NO_UNDERSCORES`, `syscall_error`, `SYS_ify(syscall_name)`, `__do_syscall(syscall_name)`, `PSEUDO(name`, `syscall_name`, `args)`, `PSEUDO_NOERRNO(name`, `syscall_name`, `args)`, `PSEUDO_END(sym)`, `and 6 more; entry points or functions name`, `C_SYMBOL_NAME(name); syscall references syscall_name`.

## Control Flow
Consumers include this header, then preprocessor guards expose architecture constants, typedefs, structs, and inline macros without runtime control flow. It is reached through `<common/sysdep.h>`.

## Dependencies
direct includes `<common/sysdep.h>`; the `nds32` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated into libc symbol resolution through `name`, with weak or hidden aliases controlling public versus internal names where present.

## Risks
ABI drift against Linux kernel headers or compiler target definitions can change structure layout, constants, or register naming visible to applications.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
