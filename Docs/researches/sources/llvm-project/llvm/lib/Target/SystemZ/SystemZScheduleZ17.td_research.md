# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZ17.td

Source group: `group-006597-f04aa3546c71`
Grouped report: `Docs/researches/groups/group-006597-f04aa3546c71_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZ17.td`
Purpose: TableGen scheduling model for the z17 SystemZ CPU. It defines machine-wide decode/issue limits plus per-instruction `InstRW` mappings that drive post-isel scheduling and cost heuristics.

Important symbols/configuration: `Z17Model` sets `IssueWidth = 6`, `MicroOpBufferSize = 60`, `MispredictPenalty = 20`, `PostRAScheduler = 1`, and `UnsupportedFeatures = Arch15UnsupportedFeatures.List`. Core scheduling building blocks are decoder group markers (`NormalGr`, `BeginGroup`, `EndGroup`, `Cracked`, `GroupAlone{,2,3}`), latency shorthands (`WLat1..WLat30`, `LSULatency`), read adjustment (`RegReadAdv`), and execution resources (`Z17_FXaUnit`, `Z17_FXbUnit`, `Z17_LSUnit`, `Z17_VecUnit`, `Z17_VecFPdUnit`, `Z17_VBUnit`, `Z17_MCD`). `InstRW` rules are regex-based and cover scalar integer, FP/HFP/DFP, vector, string, system, transactional, and assist instructions.

Dependencies/integration: This file depends on shared TableGen definitions such as `SchedMachineModel`, `ProcResource`, `SchedWrite`, `InstRW`, and externally-defined feature lists/opcode names. It integrates with SystemZ instruction definitions by matching mnemonic regexes and assigning scheduler classes used by LLVM’s machine scheduler and itinerary-like cost logic.

Risks: The file is heavily regex-driven and copy-heavy; a wrong regexp, overlap, or missing new mnemonic can silently mis-model scheduling. Long stretches of `WLat30`/`MCD` are coarse approximations for complex instructions. Duplication across CPU generations increases divergence risk. `LoadLatency` is intentionally bypassed in favor of `LSULatency`, which is easy to overlook.

Study notes: z17 is notably richer than older models: split integer pipes (`FXa`/`FXb`), explicit vector subresources, a blocking FP divide/sqrt vector resource, and a virtual branch unit. It is a good reference for how newer SystemZ models encode vector-heavy and special-function behavior.
