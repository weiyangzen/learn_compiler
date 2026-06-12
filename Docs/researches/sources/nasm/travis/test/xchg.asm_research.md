# Research: sources/nasm/travis/test/xchg.asm

## Purpose
This fixture validates `xchg` encodings and optimization differences across 16-, 32-, and 64-bit modes.

## Important APIs/Data Structures
It defines macro `x 2`, which emits five operand permutations for each pair: `xchg %1,%2`, reversed, same-register, register-memory, and memory-register. `MEM` is redefined as `[bx]`, `[ebx]`, and `[rbx]` for the three mode blocks.

## Control Flow
The file emits a dense matrix of `xchg` forms in `bits 16`, `bits 32`, and `bits 64`, aligning the 32-bit and 64-bit sections to 64 bytes. The 64-bit block includes low-byte extended registers, R8-R15 byte/word/dword/qword registers, and RAX special forms.

## Dependencies
It depends on NASM macro expansion, mode switching, register class definitions, memory addressing syntax, special accumulator `xchg` short encodings, and optimizer behavior under `-Ox` versus `-O0`.

## Integration Points
The paired JSON defines an optimized binary comparison and a non-updating `-O0` variant referencing the same fixture.

## Risks
`xchg ax/eax/rax, reg` has compact encodings that optimizer settings can affect. High-byte and REX byte-register interactions in 64-bit mode are also fragile.

## Test/Build Signals
Stable `xchg.bin` under `-Ox` and successful comparison of the `-O0` variant indicate encoding and optimization behavior remains expected.
