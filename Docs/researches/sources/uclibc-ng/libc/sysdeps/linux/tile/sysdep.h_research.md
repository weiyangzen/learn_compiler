# Research: sources/uclibc-ng/libc/sysdeps/linux/tile/sysdep.h

## Purpose

`sysdep.h` defines the Tile assembler and syscall macro layer used by architecture-specific libc assembly files.

## Important APIs and Data Structures

Visible declarations include macros `SYS_ify`, `ASM_SIZE_DIRECTIVE`, `ENTRY`, `END`, `syscall_error`, `L`, `REGSIZE`, `ADD_PTR`, `ADDI_PTR`, `ADDLI_PTR`, `LD_PTR`, `ST_PTR`, `SHL_PTR_ADD`, `DO_CALL`, `PSEUDO`, `ret`, `SYSCALL_ERROR_NAME`, `PSEUDO_END`, `and 5 more`, `types or tagged layouts none detected`, `functions none detected`, `and assembly/public labels name. Direct include inputs are common/sysdep.h`, `bits/wordsize.h`, `arch/abi.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the entry-point macros, syscall invocation macros, local labels, pointer-size helpers, and errno paths visible to libc internals or applications; notable gates are `defined __ASSEMBLER__`, `__WORDSIZE == 32`, `SHARED`, `IS_IN_libc || IS_IN_libpthread`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the Tile Linux ABI, compiler preprocessing, and local include inputs `common/sysdep.h`, `bits/wordsize.h`, `arch/abi.h. For public bits/ and sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng Tile sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

Risks are broad because many assembly stubs expand these macros. Incorrect PIC handling, errno storage, syscall register mapping, or CFI annotations can break multiple exported libc calls.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
