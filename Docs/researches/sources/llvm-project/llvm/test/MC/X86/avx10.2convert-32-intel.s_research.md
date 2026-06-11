# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2convert-32-intel.s

Source group: `group-006970-7de8ac5405e5`
Grouped report: `Docs/researches/groups/group-006970-7de8ac5405e5_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2convert-32-intel.s`
- Purpose: exhaustive `llvm-mc`/`FileCheck` regression test for AVX10.2 conversion instructions in 32-bit mode with Intel syntax.
- Configuration: `-triple i386 -x86-asm-syntax=intel -output-asm-variant=1 --show-encoding`. The file is encoding-driven; every case pairs printed assembly with exact EVEX byte sequences.
- Important instruction families: `vcvt2ps2phx`, `vcvtbiasph2bf8`, `vcvtbiasph2bf8s`, `vcvtbiasph2hf8`, `vcvtbiasph2hf8s`, `vcvthf82ph`, `vcvt2ph2bf8`, `vcvt2ph2bf8s`, `vcvt2ph2hf8`, `vcvt2ph2hf8s`, `vcvtph2bf8`, `vcvtph2bf8s`, `vcvtph2hf8`, `vcvtph2hf8s`.
- Coverage focus: `xmm`/`ymm`/`zmm` widths, `{k7}` masking, `{z}` zeroing, `{rn-sae}`/`{rz-sae}` rounding controls where legal, scalar broadcast forms like `{1to4}`/`{1to8}`/`{1to16}`/`{1to32}`, and varied 32-bit addressing/displacements.
- Dependencies and integration role: depends on the X86 MC parser, EVEX encoder, Intel-syntax printer, and FileCheck text matching. It locks down syntax acceptance plus exact machine-code emission for new AVX10.2 convert opcodes.
- Risks: purely positive tests; no diagnostics or semantic execution checks. The file is highly repetitive, so omissions or copy/paste drift are possible despite the breadth.
- Study notes: good file for learning how EVEX fields change with vector length, masking/zeroing, broadcast, and memory tuple type; the displacement limits show tuple-scaling behavior for different operand widths.
