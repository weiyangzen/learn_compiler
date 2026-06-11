# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2minmax-64-att.s

Source group: `group-006971-c89b096ea2bc`
Grouped report: `Docs/researches/groups/group-006971-c89b096ea2bc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2minmax-64-att.s`
Purpose: assembler/encoding regression test for AVX10.2 `vminmax*` forms in 64-bit AT&T syntax, checked via `llvm-mc -triple x86_64 --show-encoding | FileCheck`.

Important symbols/configuration:
- Exercises `vminmaxbf16`, `vminmaxpd`, `vminmaxph`, `vminmaxps`, and scalar `vminmaxsd/sh/ss`.
- Uses immediate control byte `$123` on every form, so the test covers the trailing imm8 emission as well as mnemonic parsing.
- Covers `xmm`/`ymm`/`zmm`, `{%k7}`, `{z}`, memory operands, broadcast forms like `{1to8}`/`{1to16}`/`{1to32}`, and `{sae}` where the ISA allows it.
- Distinguishes packed opcode `0x52` from scalar opcode `0x53` in the expected encodings.

Dependencies/integration:
- Depends on LLVM X86 MC parser, EVEX encoder, AT&T pretty-printer, and FileCheck byte matching.
- Serves as backend coverage for AVX10.2 instruction definition changes, especially EVEX bits for vector length, masking, zeroing, SAE, and broadcast.

Risks:
- Pure positive coverage: no invalid-syntax or invalid-combination cases.
- Large duplicated matrix makes drift easy if one syntax/width variant is updated without the others.
- Tests encoding bytes and printed asm, but not semantic execution.

Study notes:
- The memory cases are chosen around EVEX compressed-disp boundaries (`2032/4064/8128`, `-256/-512/-1024/-2048`) to validate scale-sensitive displacement encoding.
- Broadcast lane counts track element width: BF16/PH use 16-bit element broadcasts, PS uses 32-bit, PD uses 64-bit.
- Scalar forms keep the same immediate model but narrow addressing/broadcast behavior accordingly.
