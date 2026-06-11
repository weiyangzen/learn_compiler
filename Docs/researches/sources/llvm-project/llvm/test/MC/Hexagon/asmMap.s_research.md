# Research: sources/llvm-project/llvm/test/MC/Hexagon/asmMap.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/asmMap.s`
Purpose: very large mapping test for assembler aliases to canonical Hexagon opcodes across loads, stores, predication, new-value stores, transformed compares, table-index aliases, vrcmpys, etc. It is a dense integration surface for parser aliasing; study notes are that many user spellings intentionally normalize to different printed mnemonics.
