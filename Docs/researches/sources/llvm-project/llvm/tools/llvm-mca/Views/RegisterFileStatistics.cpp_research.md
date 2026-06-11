# Research: sources/llvm-project/llvm/tools/llvm-mca/Views/RegisterFileStatistics.cpp

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/Views/RegisterFileStatistics.cpp`
- Purpose: tracks physical-register-file usage and move-elimination behavior during simulation.
- Important symbols: constructor sizes `PRFUsage`/`MoveElimInfo` from `MCExtraProcessorInfo`; `updateRegisterFileUsage()` accumulates current/total/max mappings per file; `updateMoveElimInfo()` inspects optimized moves, eliminated writes, and zero-propagating moves; `onEvent()` updates usage on `Dispatched` and frees mappings on `Retired`; `onCycleEnd()` folds per-cycle elimination counts into totals/max.
- Dependencies: `MCSubtargetInfo`, `MCSchedModel`, `MCExtraProcessorInfo`, `MCRegisterFileDesc`, and lowered `Instruction`/`WriteState`/`ReadState`.
- Integration role: optional statistics view enabled by `-register-file-stats`; useful only on targets that model extra processor info/register files.
- Risks: move-elimination accounting uses `Inst.getDefs()[0].getRegisterFileID()` for every def/use pair, assuming all defs map to the same register file. Targets without extra processor info collapse to a single default bucket.
- Study notes: retirement frees physical regs from event payload `FreedPhysRegs`, but dispatched usage comes from `UsedPhysRegs`, so consistency depends on pipeline event producers.
