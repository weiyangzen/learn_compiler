# Research: sources/uclibc-ng/libc/sysdeps/linux/csky/crt1.S

## Purpose
Provides the csky executable entry object that receives the kernel start stack and transfers control to uClibc-ng startup code. The source is 103 lines / 1487 bytes and belongs to the C-SKY Linux/uClibc-ng architecture port subset requested for group_007339.

## Important APIs/Data Structures
- Assembly/exported symbols: `exit`, `0`, `_start`, `__exit`.

## Control Flow
The linker places this object around program startup or init/fini sections. Control starts at the architecture entry label, prepares ABI-required registers/stack slots, calls libc startup or section bodies, then returns through the architecture branch convention.

## Dependencies
- Includes: `<sysdep.h>`.
- Depends on the csky Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Assembly dependencies include register naming, syscall trap instruction encoding, ELF symbol visibility macros, and linker section placement..

## Integration Points
- Linked into final executables or shared objects through the C runtime object sequence.

## Risks
- Register save/restore mistakes, stack alignment errors, or wrong branch delay/return conventions can corrupt execution in ways that are hard to diagnose.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng csky sysdeps build with the target cross toolchain.
- Link signal: build a trivial static and dynamic executable and verify constructors, destructors, argc/argv/envp startup, and clean exit.
