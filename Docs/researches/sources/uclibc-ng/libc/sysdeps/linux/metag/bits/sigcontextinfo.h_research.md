# Research: sources/uclibc-ng/libc/sysdeps/linux/metag/bits/sigcontextinfo.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/metag/bits/sigcontextinfo.h` defines signal-context access and handler invocation macros used by libc signal trampoline code. The file has 14 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

Important preprocessor definitions include `SIGCONTEXT`, `SIGCONTEXT_EXTRA_ARGS`, `GET_PC`, `GET_FRAME`, `GET_STACK`, `CALL_SIGHANDLER`.

## Control Flow

There is no executable runtime path in this header. Control flow is compile-time: include guards prevent duplicate definitions, feature-test macros expose selected declarations, and downstream C or assembly code consumes the constants and layouts.

## Dependencies

It also depends on the `metag` Linux kernel ABI, the uClibc generic headers/rules that include this arch fragment, and the compiler/assembler understanding of `metag` register names and calling conventions.

## Integration Points

The header is reached through generic libc public headers such as `<fcntl.h>`, `<sys/stat.h>`, `<setjmp.h>`, `<bits/syscalls.h>`, `or related uClibc internals when the configured target architecture is metag`.

## Risks

Jump-buffer or context layout drift can silently corrupt saved registers, stack pointers, signal masks, or unwind behavior. Header constants and structure padding are ABI commitments; mismatches can break binary compatibility or confuse kernel-facing tools.

## Test and Build Signals

Build signal: configure uClibc for `metag` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Header signals include preprocessing/compiling small translation units that include the public header and static assertions for structure sizes, offsets, and constant values where ABI tests exist.
