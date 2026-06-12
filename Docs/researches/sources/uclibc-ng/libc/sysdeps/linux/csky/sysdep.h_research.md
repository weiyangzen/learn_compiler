# Research: sources/uclibc-ng/libc/sysdeps/linux/csky/sysdep.h

## Purpose
Centralizes csky low-level syscall, assembly, and error-handling conventions shared by libc wrappers. The source is 212 lines / 4248 bytes and belongs to the C-SKY Linux/uClibc-ng architecture port subset requested for group_007339.

## Important APIs/Data Structures
- Assembly/exported symbols: `name`, `syscall_name`, `args`, `syscall_name`, `C_SYMBOL_NAME(name);`.
- Important macros/constants: `_LINUX_CSKY_SYSDEP_H = 1`, `SYS_ify(name) = (__NR_##name)`, `ALIGNARG(log2) = log2`, `ASM_TYPE_DIRECTIVE(name,typearg) = .type name,%##typearg;`, `ASM_SIZE_DIRECTIVE(name) = .size name,.-name`, `ENTRY(name) = \`, `END(name) = ASM_SIZE_DIRECTIVE(name)`, `ret_ERRVAL = rts`, `PSEUDO_END(name) = END(name)`, `__GET_GB = \`, `__JSR(symbol) = \`, `PSEUDO_ERRJMP = \`, `__GET_GB = #define __JSR(symbol) jsri symbol;`, `PSEUDO_ERRVAL(name`, `syscall_name`, `args) = \`, `PSEUDO_END_ERRVAL(name) = \`, `DO_CALL(syscall_name`, `args) = \`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Includes: `<common/sysdep.h>`, `<sys/syscall.h>`.
- Undefines unsupported kernel numbers/features: `SYS_ify`, `END`, `ret_ERRVAL`, `PSEUDO_END`, `PSEUDO_END_ERRVAL`, `DO_CALL`, `DO_CALL_2`, `DOARGS2_0`.
- Depends on the csky Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..

## Integration Points
- Compiled into the architecture-specific libc object set and reached through standard libc symbols or internal low-level hooks.
- Integrates with generated syscall wrappers throughout libc.

## Risks
- Incorrect syscall numbering, argument placement, or error-range checks will affect many libc wrappers at once.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng csky sysdeps build with the target cross toolchain.
- Runtime signal: call known-success and known-failing syscalls and confirm return values and errno translation.
