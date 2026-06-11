# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64e-authenticated-pointer-reloc.s

Source group: `group-006745-d0abbcdc5857`
Grouped report: `Docs/researches/groups/group-006745-d0abbcdc5857_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64e-authenticated-pointer-reloc.s`
- Purpose: validates assembly syntax, section data encoding, and relocation records for arm64e authenticated pointer relocations in Mach-O.
- Important symbols/config: `.quad _gN@AUTH(...)` forms cover IA/IB/DA/DB keys, discriminator immediates, optional `addr`, symbol names with spaces, and addends like `(_g4 + 7)`.
- Dependencies: arm64e pointer-auth syntax parser, Mach-O `ARM64_RELOC_AUTHENTICATED_POINTER` emission, addend packing into section data, and `llvm-readobj --expand-relocs --section-data`.
- Integration role: ABI-critical coverage for authenticated pointer constants in data sections.
- Risks: exact raw section bytes and relocation ordering are highly format-specific; the test samples only `.quad` data relocations, not instruction relocations.
- Study notes: each authenticated pointer occupies one relocation plus encoded inline metadata/addend bits in the 64-bit constant payload.
