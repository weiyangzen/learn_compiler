# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/orr.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/orr.s`
Purpose: positive coverage for immediate `orr`, register `orr`, aliasing to `mov` for identical operands, predicated vector `orr`, predicate `orr` aliasing to `mov`, and MOVPRFX-compatible destructive use. Study note: this is one of the clearest files for learning LLVM’s canonical disassembly choices for SVE aliases.
