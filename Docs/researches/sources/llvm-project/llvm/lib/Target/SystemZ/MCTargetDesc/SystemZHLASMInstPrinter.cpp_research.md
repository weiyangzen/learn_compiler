# Research: sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZHLASMInstPrinter.cpp

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZHLASMInstPrinter.cpp`
Purpose: HLASM-specific `MCInstPrinter` front-end on top of TableGen-generated instruction text. Important symbols: `printFormattedRegName` strips the alphabetic prefix from register names so HLASM sees bare register numbers, and `printInst` removes the leading tab hardcoded by `AsmWriterEmitter` and replaces it with a single space. Dependencies/integration: includes `SystemZGenHLASMAsmWriter.inc`; called by the HLASM asm streamer and also indirectly by inline-asm formatting helpers. Risks/study notes: register-name assumptions are asserted (`letter` + `digit`), so generated register naming must stay compatible.
