# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/sysdep.h

## Purpose

`sysdep.h` defines the x86_64 assembler and syscall macro layer used by architecture-specific libc assembly files.

## Important APIs and Data Structures

Visible declarations include macros `_LINUX_X86_64_SYSDEP_H`, `ALIGNARG`, `ASM_TYPE_DIRECTIVE`, `ASM_SIZE_DIRECTIVE`, `NO_UNDERSCORES`, `ENTRY`, `END`, `syscall_error`, `mcount`, `PSEUDO`, `PSEUDO_END`, `JUMPTARGET`, `L`, `SYS_ify`, `__NR_pread`, `__NR_pwrite`, `__NR_semtimedop`, `SYSCALL_ERROR_LABEL`, `and 15 more`, `types or tagged layouts none detected`, `functions none detected`, `and assembly/public labels name`, `ERROR_HANDLER. Direct include inputs are sys/syscall.h`, `common/sysdep.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the entry-point macros, syscall invocation macros, local labels, pointer-size helpers, and errno paths visible to libc internals or applications; notable gates are `_LINUX_X86_64_SYSDEP_H`, `__ASSEMBLER__`, `NO_UNDERSCORES`, `__PIC__`, `L`, `!defined __NR_pread && defined __NR_pread64`, `!defined __NR_pwrite && defined __NR_pwrite64`, `__NR_semtimedop`, `USE___THREAD`, `defined _LIBC_REENTRANT`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs `sys/syscall.h`, `common/sysdep.h. For public bits/ and sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

Risks are broad because many assembly stubs expand these macros. Incorrect PIC handling, errno storage, syscall register mapping, or CFI annotations can break multiple exported libc calls.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
