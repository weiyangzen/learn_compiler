# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/WebAssembly/MCTargetDesc/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/WebAssembly/MCTargetDesc/BUILD.gn`
Purpose: defines `LLVMWebAssemblyDesc`. Key symbols: asm writer, MC code emitter, register/subtarget info, `group("tablegen")` exposing register info; sources include backend, printer, asm info, code emitter, target desc/streamer, type utilities, wasm object writer. Dependencies: CodeGen, MC, Support, TargetInfo, Utils, TargetParser. Integration: MC/object-emission layer for wasm. Risks/study: target-specific type utilities straddle desc and utils layers.
