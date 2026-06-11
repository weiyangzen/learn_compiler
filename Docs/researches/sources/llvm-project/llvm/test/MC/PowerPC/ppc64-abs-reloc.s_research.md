# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-abs-reloc.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-abs-reloc.s`
Tests low-part relocation/immediate folding for large absolute differences like `(lab2-test)@l` and raw constant `8389632@l` in load instructions (`lxv`, `ld`, `lwz`). The goal is to ensure low-16 extraction/folding yields the expected signed displacement without spurious reloc issues.
