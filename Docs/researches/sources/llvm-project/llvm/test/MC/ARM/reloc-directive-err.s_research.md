# Research: sources/llvm-project/llvm/test/MC/ARM/reloc-directive-err.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/reloc-directive-err.s`
Negative `.reloc` directive test for an unknown relocation name `R_INVALID`. It also checks the textual printer path keeps the bad relocation name intact before object emission rejects it. Integration role: `.reloc` parsing/printing/validation pipeline.
