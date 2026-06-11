# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCSchedule440.td

Source group: `group-006556-5dffd3584fa3`
Grouped report: `Docs/researches/groups/group-006556-5dffd3584fa3_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCSchedule440.td`
- Purpose: Detailed itinerary and machine-model description for PPC 440 / 450-style cores.
- Key symbols/config: functional units such as `P440_DISS1`, `P440_IRACC`, `P440_AGEN`, `P440_FWB`; bypasses `P440_GPR_Bypass`, `P440_FPR_Bypass`; `PPC440Itineraries`; `PPC440Model`.
- Modeling style: Multi-stage itineraries capture dispatch, register access, execution, cache, and writeback phases. Comments document special holds for `lwarx/stwcx.`, sync-like instructions, and floating-point pipeline behavior.
- Dependencies: Uses shared `IIC_*` classes from `PPCSchedule.td`.
- Integration role: Supplies instruction latency/resource data and coarse machine-model parameters (`IssueWidth = 2`, `LoadLatency = 5`, `CompleteModel = 0`) for scheduling and heuristics.
- Risks/study notes: This is explicitly a partial model (`CompleteModel = 0`) and mixes core 440 comments with Blue Gene FP assumptions. Correctness is not at risk, but performance tuning quality depends on these approximations.
