# Research: sources/llvm-project/llvm/test/MC/X86/amx-avx512-att.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/amx-avx512-att.s`
- Purpose: ATT-syntax encoding coverage for AMX/AVX512 tile-row conversion and movement instructions.
- Important symbols/configuration: `tcvtrowd2ps`, `tcvtrowps2bf16{h,l}`, `tcvtrowps2ph{h,l}`, `tilemovrow`; operands mix `%tmm`, `%zmm`, GPR row selectors, and immediate row indices.
- Integration role: validates new parser/encoder support for tile-row instructions in ATT syntax.
- Risks/study notes: only positive encoding coverage is visible; masking/error cases are absent.
