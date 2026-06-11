# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-cfi-verify/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-cfi-verify/BUILD.gn`
Purpose: builds `llvm-cfi-verify`. Key symbols: depends on local `lib`, symbolize, MC/MCParser, Object, Support, and all-target asm parser/desc/disassembler/info groups. Integration: cross-target control-flow-integrity verification tool. Risks/study: all-target deps mean build size and registration breadth are substantial.
