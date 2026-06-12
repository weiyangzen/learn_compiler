# Research: sources/valgrind/none/tests/amd64/pcmpstr64w.c

## Purpose
This amd64 regression test validates the core arithmetic of wide-character SSE4.2 `pcmp{e,i}str{i,m}` behavior by driving hardware `pcmpistri` cases and comparing them with a local C model. It focuses on 16-bit element semantics, including equal-each, equal-any, equal-ordered, and unsigned range aggregation.

## Important APIs/Data Structures
The central data structure is `V128`, a 128-bit union exposing byte, 16-bit, and 32-bit views. Helper APIs include `expand()` for converting compact hex summaries to vector bytes, `zmask_from_V128()` for implicit string terminator masks, `clz32()`/`ctz32()` for index selection, and `pcmpXstrX_WRK_wide()` for software emulation. Hardware wrappers named `h_pcmpistri_*` run one immediate value through inline assembly; software wrappers named `s_pcmpistri_*` call the model.

## Control Flow
`main()` calls a series of `istri_*()` test groups. Each group passes many vector summary pairs to `try_istri()`, which expands inputs, runs the hardware and software implementations, and prints both packed results. `pcmpXstrX_WRK_wide()` decodes the `imm8` format, aggregation, polarity, and index bits, rejects unsupported immediates, computes an 8-bit intermediate result, and delegates index/flag generation to `PCMPxSTRx_WRK_gen_output_fmt_I_wide()`.

## Dependencies
The file uses only standard C headers plus GCC-style amd64 inline assembly. It requires SSE4.2 assembler and CPU/runtime support for `pcmpistri`.

## Integration Points
The amd64 `Makefile.am` lists `pcmpstr64w.stdout.exp` and `pcmpstr64w.vgtest`, and conditionally adds `pcmpstr64w` to `check_PROGRAMS` with the other SSE4 tests.

## Risks
The software model explicitly supports only selected immediate values; extending the test requires validating additional cases before allowing them. The inline assembly captures only masked OSZACP flags and ECX, so bugs outside that observable surface are not covered. Type punning through `V128` assumes the intended little-endian layout.

## Test/Build Signals
A successful run prints matching hardware/software result fields without the `!!!!` mismatch marker. Build success also signals that the compiler and assembler accepted the SSE4.2 instructions.
