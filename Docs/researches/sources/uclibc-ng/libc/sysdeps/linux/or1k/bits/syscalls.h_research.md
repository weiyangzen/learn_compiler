# Research: sources/uclibc-ng/libc/sysdeps/linux/or1k/bits/syscalls.h

## Purpose
Defines OR1K inline syscall macros and assembly `DO_CALL` support.

## Important APIs/Data Structures
The important surface includes macros/constants `_BITS_SYSCALLS_H`, `DO_CALL(syscall_name)`, `INTERNAL_SYSCALL_NCS(name`, `err`, `nr`, `args...)`, `LOAD_ARGS_0()`, `ASM_ARGS_OUT_0`, `ASM_ARGS_IN_0`, `ASM_CLOBBERS_0`, `LOAD_ARGS_1(a)`, `ASM_ARGS_OUT_1`, `ASM_ARGS_IN_1`, `and 21 more; syscall references syscall_name`.

## Control Flow
The C path places the syscall number/result in `r11`, binds arguments to `r3` through `r8`, emits `l.sys 1`, follows with `l.nop`, and lists caller-save clobbers. The assembly `DO_CALL` loads `SYS_ify(syscall_name)` into `r11` before `l.sys 1`.

## Dependencies
direct includes `<errno.h>`; the `or1k` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated through public libc headers that include architecture `<bits/...>` fragments; applications normally do not include it directly unless the guard permits it.

## Risks
The extensive clobber list and argument output constraints are required to keep GCC from reusing syscall-destroyed registers.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
