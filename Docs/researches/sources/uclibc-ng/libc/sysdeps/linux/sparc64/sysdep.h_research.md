# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/sysdep.h

## Purpose

`sysdep.h` defines the SPARC64 assembler and syscall macro layer used by architecture-specific libc assembly files.

## Important APIs and Data Structures

Visible declarations include macros `_LINUX_SPARC64_SYSDEP_H`, `SYS_ify`, `SPARC_PIC_THUNK`, `SPARC_PIC_THUNK_CALL`, `SETUP_PIC_REG`, `SETUP_PIC_REG_LEAF`, `LOADSYSCALL`, `ENTRY`, `END`, `ENTRY_NOCFI`, `END_NOCFI`, `LOC`, `PSEUDO`, `PSEUDO_NOERRNO`, `PSEUDO_ERRVAL`, `PSEUDO_END`, `SYSCALL_ERROR_HANDLER`, `STACK_BIAS`, `types or tagged layouts none detected`, `functions none detected`, `and assembly/public labels name`, `ERROR_HANDLER. Direct include inputs are common/sysdep.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the entry-point macros, syscall invocation macros, local labels, pointer-size helpers, and errno paths visible to libc internals or applications; notable gates are `_LINUX_SPARC64_SYSDEP_H`, `__ASSEMBLER__`, `__PIC__`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the SPARC64 Linux ABI, compiler preprocessing, and local include inputs `common/sysdep.h`. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng SPARC64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

Risks are broad because many assembly stubs expand these macros. Incorrect PIC handling, errno storage, syscall register mapping, or CFI annotations can break multiple exported libc calls.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
