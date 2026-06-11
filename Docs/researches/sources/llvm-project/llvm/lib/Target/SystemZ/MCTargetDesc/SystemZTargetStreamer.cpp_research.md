# Research: sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZTargetStreamer.cpp

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZTargetStreamer.cpp`
Purpose: target-streamer implementation for SystemZ-specific assembly/object side channels. Important symbols: `emitConstantPools` materializes deferred EXRL target instructions into `.text`, and `createWordDiffExpr` differs between HLASM and GOFF because HLASM cannot encode multi-operation expressions directly and therefore emits a temporary `EQU` symbol first. Dependencies/integration: depends on `SystemZHLASMAsmStreamer`, `MCObjectFileInfo`, `MCSectionGOFF`, and the `EXRLTargets2Sym` cache defined in the header. Risks/study notes: HLASM expression limitations leak upward into streamer design; temporary `EQU` emission changes textual output order.
