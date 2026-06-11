# Research: sources/llvm-project/llvm/lib/Target/Xtensa/MCTargetDesc/XtensaTargetStreamer.cpp

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/MCTargetDesc/XtensaTargetStreamer.cpp`
Implements Xtensa-specific literal-pool streaming for both asm text and ELF emission. Important logic is `getLiteralSectionName`, which rewrites a base section’s `.text` naming into the corresponding `.literal` section, plus `emitLiteral`, `emitLiteralPosition`, and `startLiteralSection` in asm and ELF streamer variants. It depends on `XtensaTargetStreamer.h`, `XtensaInstPrinter`, ELF section APIs, and `MCStreamer`; this is the mechanism used by the parser’s `MOVI` expansion and `.literal` directives. Risks/study notes: only integer and symbol-ref literal payloads are accepted; section-name rewriting is string-based and assumes Xtensa section naming conventions.
