# Research: sources/musl/src/string/arm/memcpy.S

## Purpose

Architecture-specific arm optimized implementation or ABI entry for memcpy memory/string movement.

## Important APIs/Data Structures

Assembly-visible labels/symbols include: `memcpy`, `src_aligned`, `congruent_aligned32`, `cached_aligned32`, `less_than_32_left`, `non_congruent`, `loop16`, `loop8`, `loop24`, `less_than_thirtytwo`, `partial_word_tail`, `copy_last_3_and_return`.

## Control Flow

The assembly follows the target ABI entry convention, uses register-level loops or direct syscall/trampoline setup, and returns through the architecture ABI. Branches are limited to alignment, length, or child/parent result cases.

## Dependencies

Runtime/library helpers referenced include: `read`, `write`, `free`, `memcpy`.

Behavior depends on conditional compilation paths.

## Integration Points

Symbols such as `memcpy`, `src_aligned`, `congruent_aligned32`, `cached_aligned32`, `less_than_32_left` integrate this file with the C/POSIX byte, string, and wide-character APIs used pervasively by libc and application code.

## Risks

- Register save/restore offsets must match the architecture jmp_buf, signal frame, or thread ABI exactly; small layout drift can corrupt control flow.

- Assembler visibility, hidden labels, and syscall/trap sequences are build- and linker-sensitive across architectures.

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- Optimized overlap/alignment paths must still match byte-exact libc semantics for zero lengths, unaligned addresses, and NUL terminators.

## Test/Build Signals

- Build signal: `sources/musl/src/string/arm/memcpy.S` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: string and memory tests cover empty inputs, overlap, alignment, embedded NUL bytes, wide characters, case folding, and return-pointer exactness.
