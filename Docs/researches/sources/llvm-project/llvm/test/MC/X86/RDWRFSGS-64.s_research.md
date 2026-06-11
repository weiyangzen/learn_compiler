# Research: sources/llvm-project/llvm/test/MC/X86/RDWRFSGS-64.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/RDWRFSGS-64.s`
- Purpose: verifies x86-64 FSGSBASE instruction encodings: `rdfsbase*`, `rdgsbase*`, `wrfsbase*`, `wrgsbase*`.
- Important coverage: 32-bit and 64-bit destination/source register widths via `%r13d` and `%r13`, using `f3 0f ae` plus REX/ModRM differences.
- Integration role and study notes: this is primarily a prefix/REX correctness test for a tightly related instruction family. There is no 32-bit companion here, reflecting visible scope only.
