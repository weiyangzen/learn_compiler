# Research: sources/llvm-project/llvm/test/MC/X86/avx512_bf16-64-intel.s

Source group: `group-006975-fd36f03c48ac`
Grouped report: `Docs/researches/groups/group-006975-fd36f03c48ac_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512_bf16-64-intel.s`
- Purpose: Intel-syntax counterpart for 64-bit BF16 base instructions.
- Key coverage: same opcode matrix as the AT&T 64-bit file with Intel operand order and memory types.
- Important configuration: Intel parser/printer enabled with `-output-asm-variant=1`.
- Dependencies: X86 MC Intel syntax frontend, EVEX encoder, FileCheck.
- Integration role: completes syntax parity for BF16 base instructions in 64-bit mode.
- Risks/study notes: especially useful for verifying that high-register numbering and `ptr` annotations survive round-trip printing.
