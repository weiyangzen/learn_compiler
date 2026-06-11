# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AVR/MCTargetDesc/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AVR/MCTargetDesc/BUILD.gn`
Purpose: defines `LLVMAVRDesc`. Key symbols: generated asm writer/instr/register/subtarget info and MC code emitter, with public deps directly on generated info instead of a separate tablegen group. Sources cover backend, ELF streamer/writer, inst printer, asm info, exprs, target streamer. Integration: AVR MC support. Risks/study: simpler structure than larger backends.
