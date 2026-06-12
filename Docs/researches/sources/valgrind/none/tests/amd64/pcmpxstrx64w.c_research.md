# Research: sources/valgrind/none/tests/amd64/pcmpxstrx64w.c

## Purpose
This file is the wide-character counterpart to `pcmpxstrx64.c`. It checks SSE4.2 16-bit character variants for implicit-vs-explicit length behavior and index-vs-mask output behavior, without deeply validating the core comparison arithmetic.

## Important APIs/Data Structures
`V128` is a 16-byte vector storage type representing eight wide elements. `show_V128()` formats vector data, `expand()` builds byte patterns from 16-character summaries, and `one_test()` manages the register/memory block used to stage inputs and observe outputs. The test block stores two vector arguments, `rdx`, `rax`, input/output `xmm0`, `rcx`, and captured `rflags`.

## Control Flow
`main()` supplies representative wide-vector summaries and explicit lengths to `one_test()`. For each test case, `one_test()` executes the ISTRI, ISTRM, ESTRI, and ESTRM instruction forms with wide immediates `0x4B` and `0x0B`. After each instruction, it prints the resulting `xmm0`, `rcx`, and OSZACP-related flag bits.

## Dependencies
The test depends on standard C headers, GCC amd64 inline assembly, SSE4.2 string-compare instructions, and high XMM register availability in 64-bit mode.

## Integration Points
The amd64 test `Makefile.am` distributes `pcmpxstrx64w.stdout.exp` and `pcmpxstrx64w.vgtest`, and conditionally builds `pcmpxstrx64w` with the SSE4 group.

## Risks
The wide element semantics make endianness and byte layout important. The test focuses on chosen immediate modes and output effects; arithmetic bugs shared by all modes may require `pcmpstr64w.c` for stronger coverage. The use of negative length values relies on architecture-defined length saturation behavior.

## Test/Build Signals
Success is stable stdout for all instruction/immediate combinations. Build success signals that the toolchain can assemble the wide SSE4.2 forms.
