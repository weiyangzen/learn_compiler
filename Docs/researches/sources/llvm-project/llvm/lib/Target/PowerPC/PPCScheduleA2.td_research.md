# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleA2.td

Source group: `group-006556-5dffd3584fa3`
Grouped report: `Docs/researches/groups/group-006556-5dffd3584fa3_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleA2.td`
- Purpose: Itinerary and machine-model description for IBM A2 cores.
- Key symbols/config: functional units `A2_XU` and `A2_FU`; `PPCA2Itineraries`; `PPCA2Model`.
- Modeling style: Much simpler than 440; nearly all ops are single-stage itineraries with latency expressed via operand cycles, including large fixed costs for divides, square roots, and reservation-based atomics.
- Dependencies: Uses the same shared `IIC_*` classes declared in `PPCSchedule.td`.
- Integration role: Feeds A2-specific scheduling/cost heuristics with `IssueWidth = 1`, `LoadLatency = 6`, and `MispredictPenalty = 13`.
- Risks/study notes: Also marked incomplete (`CompleteModel = 0`). Load/store and atomic timings are policy choices rather than exhaustive microarchitectural modeling, so performance investigations should treat them as heuristic inputs, not ground truth.
