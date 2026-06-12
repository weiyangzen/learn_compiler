# Research: sources/uclibc-ng/libc/sysdeps/linux/metag/sys/io.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/metag/sys/io.h` declares architecture-specific port I/O privilege and in/out functions for low-level programs for the `metag` port. The file has 47 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

C function-like declarations or definitions found in the file include `extern int ioperm (unsigned long int __from`, `unsigned long int __num,`, `extern int iopl (int __level) __THROW;`, `extern unsigned char inb (unsigned long int port) __THROW;`, `extern unsigned short int inw (unsigned long int port) __THROW;`, `extern unsigned long int inl (unsigned long int port) __THROW;`, `extern void outb (unsigned char value`, `unsigned long int port) __THROW;`, `extern void outw (unsigned short value`, `unsigned long int port) __THROW;`, `extern void outl (unsigned long value`, `unsigned long int port) __THROW;. Important preprocessor definitions include _SYS_IO_H. The file directly includes or imports #include <features.h>`.

## Control Flow

There is no executable runtime path in this header. Control flow is compile-time: include guards prevent duplicate definitions, feature-test macros expose selected declarations, and downstream C or assembly code consumes the constants and layouts.

## Dependencies

Direct dependencies are `#include <features.h>`. It also depends on the `metag` Linux kernel ABI, the uClibc generic headers/rules that include this arch fragment, and the compiler/assembler understanding of `metag` register names and calling conventions.

## Integration Points

The header is part of the public `<sys/...>` ABI surface for the `metag` port and must match both Linux UAPI expectations and libc consumers such as debuggers, signal code, and context APIs.

## Risks

Header constants and structure padding are ABI commitments; mismatches can break binary compatibility or confuse kernel-facing tools.

## Test and Build Signals

Build signal: configure uClibc for `metag` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked. Header signals include preprocessing/compiling small translation units that include the public header and static assertions for structure sizes, offsets, and constant values where ABI tests exist.
