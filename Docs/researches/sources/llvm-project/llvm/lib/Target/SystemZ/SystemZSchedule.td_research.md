# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZSchedule.td

Source group: `group-006595-0a904b268f08`
Grouped report: `Docs/researches/groups/group-006595-0a904b268f08_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZSchedule.td`

- Purpose: defines target-wide scheduling resource names and pulls in per-processor scheduling models.
- Important symbols/configuration: decoder-grouping `SchedWrite`s (`NormalGr`, `Cracked`, `GroupAlone*`, `BeginGroup`, `EndGroup`), parameterized latency marker `LSULatency`, generic write-latency families `WLat1..WLat30` and `WLat*LSU`, delayed register read `RegReadAdv`, execution-resource name families (`FXa*`, `FXb*`, `LSU*`, vector units, `FPU`/`DFU`), and special resources `VecFPd`, `VBU`, `MCD`.
- Dependencies: LLVM TableGen scheduling model infrastructure and included per-CPU schedule files `SystemZScheduleZ17.td` down to `SystemZScheduleZ196.td`.
- Integration role: serves as the shared vocabulary layer so each CPU-specific schedule file can map instruction regexes to common latency/resource names while preserving cross-model consistency.
- Risks: resource naming consistency matters. If a per-CPU file refers to a write/read resource not defined here, scheduling generation fails; if semantically mismatched, cost modeling silently degrades across many instructions.
- Study notes: this file is mostly scaffolding. Its main value is understanding the taxonomy: decoder grouping, latency tokens, register-read timing, functional units, and the include order for concrete machine models.
