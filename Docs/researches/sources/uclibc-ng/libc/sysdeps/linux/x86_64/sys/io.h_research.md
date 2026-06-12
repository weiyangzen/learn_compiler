# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/sys/io.h

## Purpose

`sys/io.h` implements x86_64 port I/O helpers and permission APIs for user-space hardware access.

## Important APIs and Data Structures

Visible declarations include macros `_SYS_IO_H`, `types or tagged layouts none detected`, `functions inb`, `inb_p`, `inw`, `inw_p`, `inl`, `inl_p`, `outb`, `outb_p`, `outw`, `outw_p`, `outl`, `outl_p`, `insb`, `insw`, `insl`, `outsb`, `outsw`, `outsl`, `and assembly/public labels none detected. Direct include inputs are features.h`.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the `inb/inw/inl`, `delayed input helpers`, `outb/outw/outl`, `and iopl/ioperm declarations visible to libc internals or applications; notable gates are _SYS_IO_H`, `defined __UCLIBC_LINUX_SPECIFIC__`, `defined __GNUC__ && __GNUC__ >= 2`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs `features.h`. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

Inline I/O assembly is privilege- and ordering-sensitive. Constraint mistakes or missing volatility can issue wrong port accesses; permission wrappers must match kernel expectations.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
