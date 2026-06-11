# Research: sources/llvm-project/llvm/test/MC/X86/avx-64-intel.s

Source group: `group-006966-f2e08ce374cc`
Grouped report: `Docs/researches/groups/group-006966-f2e08ce374cc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx-64-intel.s`
Purpose: 64-bit Intel-syntax MC regression for mixed AVX-era instructions and encodings. Important coverage includes `vgather*`/`vpgather*`, `vcvtpd2ps`, `vcvtpd2dq`, `vcvttpd2dq`, `vpmaddwd`, and `vextractps`, with both register and memory forms, high registers (`r15`, `xmm15`, `ymm15`), SIB addressing, and large positive/negative displacements. Dependencies/config: `llvm-mc` runs with `-triple x86_64-unknown-unknown -x86-asm-syntax=intel -output-asm-variant=1 --show-encoding`, then `FileCheck` matches disassembly text plus exact byte sequences. Integration role: validates the X86 Intel parser, operand-size selection, VEX encoding, and address encoding logic in the MC layer. Risks/study notes: this file is broad rather than exhaustive per mnemonic; the most useful details to study are gather index register class distinctions, VEX prefix changes between `xmm`/`ymm`, and displacement edge cases around `vpmaddwd`.
