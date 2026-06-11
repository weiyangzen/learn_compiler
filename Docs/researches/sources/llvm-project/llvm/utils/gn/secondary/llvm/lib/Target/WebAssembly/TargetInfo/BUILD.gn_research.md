# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/WebAssembly/TargetInfo/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/WebAssembly/TargetInfo/BUILD.gn`
Purpose: builds `LLVMWebAssemblyInfo`. Key symbols: target-local generated `WebAssemblyGenInstrInfo` is exposed publicly from `TargetInfo`, unlike many targets; source is `WebAssemblyTargetInfo.cpp`. Dependencies: `Support`. Integration: target info also serves as generated instr-info provider. Risks/study: this slightly unusual placement matters for include dependencies.
