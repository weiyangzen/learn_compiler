# Research: sources/llvm-project/llvm/test/MC/X86/Relocations/evex-mem.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/Relocations/evex-mem.s`
- Purpose: relocation/disassembly regression for EVEX-encoded memory operands using RIP-relative references.
- Important symbols/configuration: object emission plus `llvm-objdump -dr`; expected relocation for each memory reference is `R_X86_64_PC32 foo-0x4`; includes explicit `{evex} vucomiss`.
- Integration role and study notes: this file ties encoder output to ELF relocation choice, not just raw bytes. It is especially relevant for new EVEX scalar/memory forms where relocation plumbing can regress separately from opcode emission.
