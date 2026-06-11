# Research: sources/llvm-project/llvm/lib/Target/Xtensa/AsmParser/XtensaAsmParser.cpp

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/AsmParser/XtensaAsmParser.cpp`
Implements the Xtensa assembly parser, operand model, matcher integration, directive handling, and a small instruction post-processing layer. Important pieces are `XtensaOperand` with many immediate-class predicates used by TableGen matching, parser helpers for generic/SR/UR registers and `.literal`/`.literal_position`, and `processInstruction`, which rewrites out-of-range or symbolic `MOVI` into `L32R` plus emitted literal-pool entries through `XtensaTargetStreamer`. It depends on generated asm matcher code, target-streamer support, `Xtensa::checkRegister`, and MC parser infrastructure, making it the front door for textual Xtensa assembly. Risks/study notes: operand modifiers are unimplemented (`parseOperandWithModifier` always fails), PC-relative target parsing rejects constants, and much ISA legality is feature-gated here rather than later.
