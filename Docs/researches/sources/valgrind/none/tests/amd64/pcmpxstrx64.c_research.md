# Research: sources/valgrind/none/tests/amd64/pcmpxstrx64.c

## Purpose
This amd64 SSE4.2 test checks the observable differences among implicit-length and explicit-length byte string comparison instructions, and between index and mask output forms. It intentionally does not model the detailed comparison arithmetic; it probes instruction-family wiring, argument length handling, destination effects, and flags.

## Important APIs/Data Structures
`V128` is a 16-byte array used for XMM inputs and outputs. `show_V128()` prints vectors high byte first, and `expand()` maps 16 hex summary characters into repeated-nibble byte values. `one_test()` is the main test harness and owns an 80-byte `ULong block` containing input vectors, `rdx`, `rax`, saved `xmm0`, saved `rcx`, and captured flags.

## Control Flow
`main()` calls `one_test()` with representative input strings and explicit-length values, including zero, positive, boundary, and negative lengths. `one_test()` repeatedly resets the block to `0x55`, loads XMM and integer registers, executes `pcmpistri`, `pcmpistrm`, `pcmpestri`, and `pcmpestrm` for immediates `0x4A` and `0x0A`, stores `xmm0`, `cx`, and `rflags`, then prints the result for each variant.

## Dependencies
The test uses `<string.h>`, `<stdio.h>`, `<assert.h>`, amd64 registers including high XMM registers, and GCC inline assembly. It requires SSE4.2 support and an assembler that accepts the `pcmp*str*` mnemonics.

## Integration Points
`sources/valgrind/none/tests/amd64/Makefile.am` distributes `pcmpxstrx64.stdout.exp` and `pcmpxstrx64.vgtest`, and conditionally builds `pcmpxstrx64` with the SSE4 test set.

## Risks
The test output depends on exact architectural handling of explicit lengths in `rax`/`rdx` and implicit NUL termination. The clobber list uses fixed registers, so compiler/ABI assumptions are important. It validates selected immediates only.

## Test/Build Signals
The expected signal is stable stdout showing `xmm0`, `rcx`, and masked flags for each instruction variant. Compilation failure usually indicates missing SSE4.2 assembler support.
