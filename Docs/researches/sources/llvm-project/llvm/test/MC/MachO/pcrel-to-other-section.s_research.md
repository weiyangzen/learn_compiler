# Research: sources/llvm-project/llvm/test/MC/MachO/pcrel-to-other-section.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/pcrel-to-other-section.s`
Purpose: verifies a PC-relative call from `__TEXT,__StaticInit` to undefined `foo` gets a relocation in that section even though another section precedes it. The expected encoding is `E8FAFFFF FF` with one `GENERIC_RELOC_VANILLA`. Integration role: protects per-section PC-relative relocation offsets.
