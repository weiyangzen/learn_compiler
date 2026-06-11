# Research: sources/llvm-project/llvm/test/MC/MachO/AArch64/darwin-ARM64-reloc.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/darwin-ARM64-reloc.s`
Dense Mach-O relocation coverage for AArch64 branches, `adrp`/`page`/`pageoff`, GOT loads, addends, subtractors, and pointer-to-GOT relocations in text and data. This is the strongest relocation-mechanics file in the subset: it tests not just kinds but also pairing/order of addend relocations and section-vs-symbol selection.
