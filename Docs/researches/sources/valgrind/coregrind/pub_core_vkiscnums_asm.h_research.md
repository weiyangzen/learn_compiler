# Research: sources/valgrind/coregrind/pub_core_vkiscnums_asm.h

## Purpose
This header provides the assembly-safe core wrapper for syscall-number definitions. It exists so assembly code can include syscall constants without pulling in C-only declarations.

## Important APIs/Data Structures
- Includes `pub_tool_vkiscnums_asm.h`, the tool/shared assembly-compatible syscall-number layer.
- Exposes no functions or structs of its own.
- Uses a standard include guard to make it safe for repeated inclusion.

## Control Flow
Assembly files include this header to get syscall-number macros. C files normally include `pub_core_vkiscnums.h`, which in turn includes this header before adding C-level tool syscall declarations.

## Dependencies
The only direct dependency is `pub_tool_vkiscnums_asm.h`. The actual constants are determined by build-selected platform VKI headers.

## Integration Points
Trampoline and syscall assembly are the primary consumers. The header must stay minimal so it remains valid in assembly preprocessing contexts.

## Risks
Adding C syntax here would break assembly builds. Divergence from `pub_core_vkiscnums.h` would make syscall numbers inconsistent between C and assembly paths.

## Test/Build Signals
Assembly compilation is the key signal. Syscall wrapper and trampoline runtime tests indirectly validate that constants match the running platform ABI.
