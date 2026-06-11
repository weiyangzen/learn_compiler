# Research: sources/llvm-project/llvm/test/MC/X86/avx_ne_convert-32-intel.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx_ne_convert-32-intel.s`
- Purpose: Intel-syntax twin of the 32-bit NE-convert test.
- Important configuration: typed memory operands (`word ptr`, `xmmword ptr`, `ymmword ptr`) make the required source width explicit; also checks `{vex} vcvtneps2bf16`.
- Dependencies/integration: Intel parser and memory-type validation layered over the same VEX encoder.
- Integration role: ensures the frontend correctly interprets the family’s varied source widths in Intel syntax.
- Risks/study notes: this file is especially useful for understanding operand typing, since Intel syntax exposes distinctions that are implicit in AT&T spellings.
