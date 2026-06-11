# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/Hexagon/MCTargetDesc/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/Hexagon/MCTargetDesc/BUILD.gn`
Purpose: defines `LLVMHexagonDesc`. Key symbols: generated asm writer/instr/register/subtarget info and emitter; sources include checker, compound/duplex info, ELF streamer, shuffler, and target desc. Dependencies: MC, Support, TargetInfo. Integration: MC layer with Hexagon-specific instruction encoding/packet details. Risks/study: MC-side shuffler/duplex handling indicates nontrivial encoding constraints.
