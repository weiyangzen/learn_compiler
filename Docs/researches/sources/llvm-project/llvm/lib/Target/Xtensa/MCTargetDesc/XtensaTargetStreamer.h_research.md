# Research: sources/llvm-project/llvm/lib/Target/Xtensa/MCTargetDesc/XtensaTargetStreamer.h

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/MCTargetDesc/XtensaTargetStreamer.h`
Declares the abstract Xtensa target-streamer API and its asm/ELF implementations. Important methods are `emitLiteral`, `emitLiteralPosition`, and `startLiteralSection`; the asm streamer writes textual directives, while the ELF streamer emits actual section/data records. It depends on `MCStreamer`, `MCELFStreamer`, and `SMLoc`, and is used by the asm parser and MC registration layer. Study note: this abstraction isolates Xtensa literal-pool behavior from the parser and assembler core.
