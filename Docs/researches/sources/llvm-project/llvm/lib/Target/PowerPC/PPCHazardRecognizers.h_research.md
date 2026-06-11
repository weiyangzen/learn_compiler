# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCHazardRecognizers.h

Source group: `group-006547-3704a54b826d`
Grouped report: `Docs/researches/groups/group-006547-3704a54b826d_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCHazardRecognizers.h`
- Purpose: declarations for the PowerPC scheduling hazard recognizers implemented in the `.cpp`.
- Important symbols:
  - `PPCDispatchGroupSBHazardRecognizer` derives from `ScoreboardHazardRecognizer`, stores current dispatch-group state, and overrides hazard/query/emit/reset methods.
  - `PPCHazardRecognizer970` derives directly from `ScheduleHazardRecognizer`, stores PPC970 dispatch state and prior-store metadata, and exposes `getHazardType`, `EmitInstruction`, `AdvanceCycle`, `Reset`.
- Dependencies:
  - Includes `PPCInstrInfo.h`, `ScheduleHazardRecognizer.h`, `ScoreboardHazardRecognizer.h`, and `SelectionDAGNodes.h`.
- Integration role:
  - Provides the scheduler-facing class interfaces used by the PowerPC backend to instantiate architecture-specific hazard models.
- Risks:
  - State is mutable across scheduling steps and tightly coupled to scheduler call order; misuse would silently corrupt grouping decisions.
- Study notes:
  - The comments are accurate summaries of intent: one recognizer is generic-dispatch-group aware, the other explicitly models PPC970 dispatch/structural hazards.
