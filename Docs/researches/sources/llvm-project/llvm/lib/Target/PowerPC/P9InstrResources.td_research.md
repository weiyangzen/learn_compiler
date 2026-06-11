# Research: sources/llvm-project/llvm/lib/Target/PowerPC/P9InstrResources.td

Source group: `group-006545-ed8b09264df2`
Grouped report: `Docs/researches/groups/group-006545-ed8b09264df2_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/P9InstrResources.td`
- Purpose: TableGen scheduling/resource model fragment for POWER9, with extensive commentary describing superslice/slice execution structure and mapping instruction groups onto those resources.
- Important symbols/configuration: resources include `P9_ALU_*`, `P9_DP_*`, `P9_PM_*`, `P9_LS_*`, `P9_DIV_*`, `P9_DFU_*`, `P9_CY_*`, execution pipelines (`IP_EXEC*`, `IP_AGEN_1C`) and dispatch slots (`DISP_*`); many groups use `instregex` to cover instruction families compactly.
- Dependencies: PPC instruction names and scheduling resource definitions from other `.td` files.
- Integration role: provides the POWER9 scheduler model used by instruction scheduling and cost modeling; unlike P10, this file contains detailed human-authored architectural rationale.
- Risks: regex-based coverage is compact but can miss or accidentally overmatch renamed instructions; many special cracked/restricted combinations encode dispatch subtleties that are easy to regress when adding opcodes. Unsupported instructions are explicitly marked with `let Unsupported = 1`.
- Study notes: useful file for understanding backend performance intent. It documents when operations can run in parallel versus sequentially, and when dispatch width, not execution latency, is the real limiter.
