# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSelectionDAGInfo.h

Source group: `group-006576-f8f565473046`
Grouped report: `Docs/researches/groups/group-006576-f8f565473046_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSelectionDAGInfo.h`
Purpose: declaration of RISC-V’s `SelectionDAGGenTargetInfo` specialization and a few lightweight helpers for generated SDNode metadata.

Important symbols/configuration: introduces `RISCVISD` TSFlag bits `HasPassthruOpMask` and `HasMaskOpMask`. `RISCVSelectionDAGInfo` exposes `verifyTargetNode`, `EmitTargetCodeForMemset`, metadata queries `hasPassthruOp`/`hasMaskOp`, and `getMAccOpcode`, which maps widening multiply opcodes to widening multiply-accumulate opcodes.

Dependencies: depends on generated node enums/descriptors from `RISCVGenSDNodeInfo.inc`, `SDNodeInfo.h`, and `SelectionDAGTargetInfo.h`.

Integration role: this header is the interface consumed by the subtarget and any SelectionDAG code wanting to inspect custom RISCVISD node traits or target-specific lowering hooks.

Risks: `getMAccOpcode` hard-fails with `llvm_unreachable` for unsupported inputs; callers must ensure only widening multiply opcodes reach it. TSFlag interpretation depends on generated node descriptions remaining synchronized with these bit assignments.

Study notes: this file is small but useful for understanding how generated SDNode descriptions carry semantic flags into hand-written lowering/combining code.
