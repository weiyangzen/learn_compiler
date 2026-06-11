# Research: sources/llvm-project/llvm/test/MC/MachO/eh-frame-reloc.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/eh-frame-reloc.s`
Purpose: ensures no relocations are emitted for a trivial `.cfi_startproc/.cfi_endproc` function across several 32-bit and 64-bit Darwin triples. `_bar` is the only symbol. Integration role: guards platform/version-specific unwind policy so empty/unneeded EH-frame relocs stay suppressed.
