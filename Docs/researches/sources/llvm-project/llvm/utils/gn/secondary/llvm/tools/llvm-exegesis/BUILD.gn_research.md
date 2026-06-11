# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-exegesis/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-exegesis/BUILD.gn`
Purpose: builds `llvm-exegesis`. Key symbols: depends on local `lib`, CodeGen, Symbolize, MC, Object, Support, and all-target asm parser/codegen/desc/disassembler/info groups; source `llvm-exegesis.cpp`. Integration: target-performance benchmarking/analysis tool. Risks/study: broad target dependencies and optional target-specific add-on libs increase build complexity.
