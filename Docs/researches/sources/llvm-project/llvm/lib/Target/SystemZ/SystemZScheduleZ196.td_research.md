# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZ196.td

Source group: `group-006597-f04aa3546c71`
Grouped report: `Docs/researches/groups/group-006597-f04aa3546c71_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZ196.td`
Purpose: Scheduling model for the older z196 CPU, used for instruction scheduling and cost estimation.

Important symbols/configuration: `Z196Model` sets `IssueWidth = 3`, `MicroOpBufferSize = 40`, `MispredictPenalty = 16`, and `UnsupportedFeatures = Arch9UnsupportedFeatures.List`. Resources are simpler than z17: `Z196_FXUnit`, `Z196_LSUnit`, `Z196_FPUnit`, `Z196_DFUnit`, and `Z196_MCD`, with `WriteRes` aliases `FXU`, `LSU`, `FPU`, `DFU`, plus timed variants `FXU2..6`, etc. It uses `NormalGr`/`GroupAlone{,2,3}` but no `Cracked` or virtual branch unit. Instruction mappings cover scalar integer, FP, HFP, DFP, system, and string/security operations.

Dependencies/integration: Same TableGen scheduling framework as other SystemZ models; it binds regex-matched instruction names to scheduler resources so generated backend tables can steer LLVM’s scheduler.

Risks: This model is materially coarser than z17. Branches are often modeled on `LSU`, complex ops fall back to `MCD`, and there is no explicit vector scheduling section here. Because the file is large and repetitive, per-op latency/resource drift across generations is easy to introduce during maintenance.

Study notes: Compared with z17/zEC12, z196 shows the baseline organization of SystemZ scheduling files: machine model header, generic latency aliases, resource definitions, then a long `InstRW` catalog. Its simpler resource graph helps when learning the backend’s scheduling vocabulary before reading newer models.
