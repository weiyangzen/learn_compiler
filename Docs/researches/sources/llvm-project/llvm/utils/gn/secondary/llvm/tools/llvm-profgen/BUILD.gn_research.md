# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-profgen/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-profgen/BUILD.gn`
Purpose: builds `llvm-profgen`. Key symbols: deps on Symbolize, IR, MC/MCDisassembler, Object, ProfileData, Support, all-target desc/disassembler/info groups, TargetParser, IPO; sources cover perf reading, missing-frame inference, profile generation, profiled binary, preinliner logic, and main. Integration: sample/profile generation from execution traces. Risks/study: heavy interaction between disassembly/symbolization and profile construction.
