# Research: sources/llvm-project/llvm/test/MC/X86/SSE4a-32.s

Source group: `group-006958-e8662e596ce5`
Grouped report: `Docs/researches/groups/group-006958-e8662e596ce5_research.md`

## `sources/llvm-project/llvm/test/MC/X86/SSE4a-32.s`
- Purpose: 32-bit MC encoding coverage for AMD SSE4a instructions.
- Important coverage: tests both immediate and register forms of `extrq`/`insertq`, plus non-temporal scalar stores `movntsd` and `movntss` across common 32-bit addressing modes.
- Configuration/details: distinguishes `66 0f 78/79` vs `f2 0f 78/79` encodings and verifies the two trailing imm8 bytes for the immediate forms.
- Dependencies: depends on mnemonic-to-opcode resolution for AMD-only instruction extensions in the X86 assembler backend.
- Integration role: catches regressions in rarely used ISA subsets that can be broken by refactors focused on Intel SSE families.
- Risks/study notes: narrow instruction set, but good at surfacing prefix confusion between scalar SSE stores and SSE4a bitfield instructions.
