# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv64/bits/endian.h

## Purpose
Publishes an architecture-specific ABI header with constants, layouts, or helper macros required by public libc headers and low-level implementation files. This file is a riscv64 abi header component; its externally visible details are the constants, layouts, symbols, and calling-convention rules listed below.

## Important APIs/Data Structures
Detected preprocessor definitions: `__BYTE_ORDER`.

## Control Flow
There is no standalone runtime path. Preprocessor guards expose constants and structures conditionally based on feature macros, word size, kernel compatibility, and libc configuration.

## Dependencies
This file depends on feature-test and architecture configuration macros. Within the restricted source set, the closest peer dependencies are files from the same `riscv64` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Included by higher-level libc public headers and internal wrappers; constants must remain compatible with Linux UAPI and uClibc-ng generic code.

## Risks
RISC-V 64-bit risks include LP64 register sizing, syscall error-range checks, atomic builtin availability, and keeping shared RISC-V headers synchronized with 64-bit ABI expectations. This file also participates in public ABI, so layout or constant changes can break already-built binaries or external tooling.

## Test/Build Signals
Build an riscv64 uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable. Compile a smoke translation unit including the public header that reaches this file, checking structure sizes and constant values against Linux headers where possible.
