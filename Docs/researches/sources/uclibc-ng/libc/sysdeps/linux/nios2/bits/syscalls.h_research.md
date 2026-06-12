# Research: sources/uclibc-ng/libc/sysdeps/linux/nios2/bits/syscalls.h

## Purpose
Defines Nios II inline and assembly syscall macros for uClibc.

## Important APIs/Data Structures
The important surface includes macros/constants `_BITS_SYSCALLS_H`, `DO_CALL(syscall_name`, `args)`, `DOARGS_0`, `DOARGS_1`, `DOARGS_2`, `DOARGS_3`, `DOARGS_4`, `DOARGS_5`, `DOARGS_6`, `INTERNAL_SYSCALL_DECL(err)`, `and 24 more; syscall references syscall_name`.

## Control Flow
Assembly `DO_CALL` loads the syscall number into `r2`, handles stack-loaded fifth and sixth arguments, and executes `trap`. C inline syscalls bind the syscall number/result to `r2`, arguments to `r4` through `r9`, and receive the error indicator through `r7`.

## Dependencies
direct includes `<errno.h>`; the `nios2` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated through public libc headers that include architecture `<bits/...>` fragments; applications normally do not include it directly unless the guard permits it.

## Risks
The split between result register `r2` and error register `r7` is central; wrappers that treat negative returns as errors would not match this ABI.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
