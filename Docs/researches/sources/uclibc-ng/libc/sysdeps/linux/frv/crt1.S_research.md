# Research: sources/uclibc-ng/libc/sysdeps/linux/frv/crt1.S

## Purpose
Provides the frv executable entry object that receives the kernel start stack and transfers control to uClibc-ng startup code. The source is 122 lines / 3805 bytes and belongs to the FR-V Linux/uClibc-ng architecture port with FDPIC support hooks subset requested for group_007339.

## Important APIs/Data Structures
- Assembly/exported symbols: `__data_start`, `_start`.

## Control Flow
The linker places this object around program startup or init/fini sections. Control starts at the architecture entry label, prepares ABI-required registers/stack slots, calls libc startup or section bodies, then returns through the architecture branch convention.

## Dependencies
- Includes: `<features.h>`.
- Depends on the frv Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Assembly dependencies include register naming, syscall trap instruction encoding, ELF symbol visibility macros, and linker section placement..

## Integration Points
- Linked into final executables or shared objects through the C runtime object sequence.

## Risks
- Register save/restore mistakes, stack alignment errors, or wrong branch delay/return conventions can corrupt execution in ways that are hard to diagnose.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng frv sysdeps build with the target cross toolchain.
- Link signal: build a trivial static and dynamic executable and verify constructors, destructors, argc/argv/envp startup, and clean exit.
