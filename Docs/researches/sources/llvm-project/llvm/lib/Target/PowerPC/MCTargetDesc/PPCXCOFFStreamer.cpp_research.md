# Research: sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCXCOFFStreamer.cpp

Source group: `group-006545-ed8b09264df2`
Grouped report: `Docs/researches/groups/group-006545-ed8b09264df2_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/MCTargetDesc/PPCXCOFFStreamer.cpp`
- Purpose: customizes XCOFF object emission so prefixed 8-byte instructions do not cross 64-byte boundaries.
- Important symbols: `emitInstruction` checks `PPCMCCodeEmitter::isPrefixedInstruction`; `emitPrefixedInstruction` uses `emitCodeAlignment(Align(64), &STI, 4)` to insert at most one 4-byte nop before emitting the instruction.
- Dependencies: `PPCMCCodeEmitter`, `MCXCOFFStreamer`, assembler/emitter interfaces.
- Integration role: object-streaming safeguard for POWER prefixed instructions under XCOFF; this is format-specific layout logic, not generic encoding logic.
- Risks: alignment is best-effort up to 4 bytes, so non-alignable cases are intentionally left unadjusted; behavior depends on fragment boundaries created by prior emission.
- Study notes: the file’s opening comment explains the architectural constraint clearly: 8-byte instructions may not straddle a 64-byte boundary.
