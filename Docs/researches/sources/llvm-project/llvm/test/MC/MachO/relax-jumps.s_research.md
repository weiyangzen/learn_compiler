# Research: sources/llvm-project/llvm/test/MC/MachO/relax-jumps.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/relax-jumps.s`
Purpose: checks i386 conditional jumps are relaxed to wide encodings when target distance exceeds short-branch range. The file inspects a hex dump after large `.space` regions to ensure the relaxed opcodes and displacements match expectations. Risk: branch relaxation is central assembler functionality and regressions are easy to miss without byte checks.
