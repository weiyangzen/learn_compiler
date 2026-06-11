# Research: sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVLegalizerInfo.h

Source group: `group-006560-2d8baafa936b`
Grouped report: `Docs/researches/groups/group-006560-2d8baafa936b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVLegalizerInfo.h`
- Purpose: declaration surface for the RISC-V legalizer.
- Important symbols: `RISCVLegalizerInfo` stores `STI`, `XLen`, and `sXLen`; overrides `legalizeCustom` and `legalizeIntrinsic`; declares helper entry points for BRJT, va_start, vscale, extension lowering, splats, subvectors, and load/store legalization.
- Dependencies: inherits `LegalizerInfo`; helper signatures expose dependence on `LegalizerHelper`, `MachineIRBuilder`, `GISelChangeObserver`, and `RISCVSubtarget`.
- Integration role: defines the contract consumed by the GlobalISel pipeline and by `RISCVSubtarget::getLegalizerInfo()`.
- Risks: header/implementation drift is visible already: `legalizeShlAshrLshr` is declared but not implemented/used in the visible `.cpp`, suggesting stale API surface or a removed refactor.
- Study notes: use this file as the map of custom legalization responsibilities; nearly every private helper corresponds to a nontrivial expansion path in the `.cpp`.
