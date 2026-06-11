# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXPrologEpilogPass.cpp

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXPrologEpilogPass.cpp`
Purpose: NVPTX-specific substitute for generic prolog/epilog insertion and frame-index elimination, adapted for a backend that keeps virtual registers unusually late.

Key symbols/configuration: `NVPTXPrologEpilogPass`, `replaceFrameIndexDebugInstr`, `calculateFrameObjectOffsets`, helper `AdjustStackOffset`, calls to `TFI.emitPrologue/emitEpilogue`.

Dependencies/integration: uses `MachineFrameInfo`, `TargetFrameLowering`, `TargetRegisterInfo`, DIExpression rewriting, and `TRI.eliminateFrameIndex`. Runs post-regalloc in place of disabled generic passes.

Risks: intentionally omits generic features noted in comments: no call stack handling, no scavenger, no stack protector path. Any divergence from generic frame-layout semantics must be maintained manually.

Study notes: understanding this file is important for NVPTX stack object placement and debug-location correctness after frame indices are resolved.
