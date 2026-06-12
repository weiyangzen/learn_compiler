# Research: sources/uclibc-ng/libc/sysdeps/linux/powerpc/crtn.S

## Purpose
Supplies ELF process startup and init/fini prologue or epilogue assembly for this architecture, bridging kernel entry state into libc startup code and constructor/destructor sections. The init/fini fragments are paired by the linker around contributed `.init`/`.fini` code; prologue and epilogue must remain balanced.

## Important APIs/Data Structures
Detected preprocessor definitions: None visible in this file. The important contract is the file presence and inclusion/build side effect rather than a named C API.

## Control Flow
Startup assembly receives the initial stack/register state from the kernel, aligns or preserves ABI-mandated registers, passes argc/argv/envp and init/fini hooks to libc startup, then terminates through libc exit handling.

## Dependencies
This file depends on adjacent architecture headers and the parent libc build. Within the restricted source set, the closest peer dependencies are files from the same `powerpc` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Linked into executable start files and constructor/destructor sections; must interoperate with dynamic loader, `__uClibc_main`, and toolchain crt conventions.

## Risks
PowerPC risks are dominated by register-save offsets, condition register and link register handling, endianness variants, kernel syscall conventions, and FPU/e500 feature conditionals. Startup code failures usually appear before libc diagnostics are available, making regressions hard to debug.

## Test/Build Signals
Build an powerpc uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Link and execute a minimal dynamically and statically linked program to confirm `_start`, init, fini, and exit sequencing.
