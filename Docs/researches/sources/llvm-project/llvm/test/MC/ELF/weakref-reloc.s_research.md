# Research: sources/llvm-project/llvm/test/MC/ELF/weakref-reloc.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/weakref-reloc.s`
Purpose: verifies relocation targets after `.weakref`, distinguishing ordinary `zed@PLT` from alias `bar -> foo`. Risk is relocations accidentally naming the alias instead of the canonical target.
