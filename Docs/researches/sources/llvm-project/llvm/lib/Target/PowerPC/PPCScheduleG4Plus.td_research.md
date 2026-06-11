# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleG4Plus.td

Source group: `group-006557-bf1fc6c4b3a6`
Grouped report: `Docs/researches/groups/group-006557-bf1fc6c4b3a6_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleG4Plus.td`
- Purpose: itinerary model for G4+ / 7450, with more integer execution width and updated latencies.
- Important symbols/config: four integer units (`G4P_IU1..IU4`), vector units, and longer explicit timings for memory, FP, and special-register ops; includes 64-bit-ish load/store classes like `LWA`, `STD`, `STDCX`.
- Dependencies/integration: selected by CPU directive/subtarget and used through old itinerary queries.
- Risks/study notes: still purely stage-count-based; several special instructions have `InstrStage<0>` or unusually large counts (`Sync`, `LMW`), which are heuristic encodings rather than literal pipeline occupancy.
