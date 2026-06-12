# Research: sources/musl/src/string/arm/__aeabi_memcpy.s

## Purpose

Architecture-specific arm optimized implementation or ABI entry for __aeabi_memcpy memory/string movement.

## Important APIs/Data Structures

Assembly-visible labels/symbols include: `__aeabi_memcpy8`, `__aeabi_memcpy4`, `__aeabi_memcpy`, `__aeabi_memmove8`, `__aeabi_memmove4`, `__aeabi_memmove`.

## Control Flow

The assembly follows the target ABI entry convention, uses register-level loops or direct syscall/trampoline setup, and returns through the architecture ABI. Branches are limited to alignment, length, or child/parent result cases.

## Dependencies

Dependencies are limited to architecture ABI conventions, included assembler definitions, and the companion musl objects that provide the public symbol declarations.

## Integration Points

Symbols such as `__aeabi_memcpy8`, `__aeabi_memcpy4`, `__aeabi_memcpy`, `__aeabi_memmove8`, `__aeabi_memmove4` integrate this file with the C/POSIX byte, string, and wide-character APIs used pervasively by libc and application code.

## Risks

- Register save/restore offsets must match the architecture jmp_buf, signal frame, or thread ABI exactly; small layout drift can corrupt control flow.

- Assembler visibility, hidden labels, and syscall/trap sequences are build- and linker-sensitive across architectures.

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- Optimized overlap/alignment paths must still match byte-exact libc semantics for zero lengths, unaligned addresses, and NUL terminators.

## Test/Build Signals

- Build signal: `sources/musl/src/string/arm/__aeabi_memcpy.s` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: string and memory tests cover empty inputs, overlap, alignment, embedded NUL bytes, wide characters, case folding, and return-pointer exactness.
