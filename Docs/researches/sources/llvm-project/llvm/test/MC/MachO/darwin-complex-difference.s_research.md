# Research: sources/llvm-project/llvm/test/MC/MachO/darwin-complex-difference.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/darwin-complex-difference.s`
Purpose: tests x86_64 subtraction relocation generation for algebraically equivalent expressions `_c - _d + 4` and `(_c - L0) - (_d - L1)`. Both should lower to `X86_64_RELOC_SUBTRACTOR` + `X86_64_RELOC_UNSIGNED` pairs against `_d` and `_c`. Risk: MC constant-folding must not over-simplify away relocatable structure.
