# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleP9.td

Source group: `group-006557-bf1fc6c4b3a6`
Grouped report: `Docs/researches/groups/group-006557-bf1fc6c4b3a6_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleP9.td`
- Purpose: complete POWER9 resource model with explicit dispatch-slice, issue-port, and execution-unit abstraction.
- Important symbols/config: `P9Model` sets wide front-end, load/mispredict, buffers, and unsupported features; defines dispatch resources (`DISPx*`, `DISP_*`), issue ports (`IP_*`), execution groups (`ALU`, `DIV`, `DP`, `LS`, `PM`, `DFU`, `BR`, `CY`), plus composite `WriteSequence`s for cracked multi-stage ops.
- Dependencies/integration: includes `P9InstrResources.td` for concrete instruction bindings; unlike older models, this one is marked `CompleteModel = 1`.
- Risks/study notes: comments distinguish fetch width from real dispatch width, which matters when interpreting `IssueWidth = 8`; one visible typo-like inconsistency is `P9_DP_26C_5` having `Latency = 22`, so this file merits cross-checking against generated resources before using values literally.
