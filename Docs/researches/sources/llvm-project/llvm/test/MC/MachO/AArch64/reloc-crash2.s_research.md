# Research: sources/llvm-project/llvm/test/MC/MachO/AArch64/reloc-crash2.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/reloc-crash2.s`
Purpose: crash-only regression coverage for an `@PAGEOFF` relocation referencing `L_bar` in another section. The key instruction is `ldr x0, [x8, L_bar@PAGEOFF]`, which must yield `ARM64_RELOC_PAGEOFF12` against symbol `ltmp1`. Integration role: protects the AArch64 Mach-O fixup path from null/invalid symbol handling during pageoff relocation creation.
