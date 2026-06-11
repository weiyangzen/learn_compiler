# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleE5500.td

Source group: `group-006557-bf1fc6c4b3a6`
Grouped report: `Docs/researches/groups/group-006557-bf1fc6c4b3a6_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCScheduleE5500.td`
- Purpose: itinerary model for 64-bit e5500, broadly similar to e500mc but with widened integer/64-bit-specific operations.
- Important symbols/config: adds two-stage CFX (`E5500_CFX_0`, `E5500_CFX_1`), 64-bit integer ops like `IIC_IntDivD`, `IIC_IntMulHD`, `IIC_IntRotateD`, `IIC_LdStLD*`, `IIC_LdStSTD*`; `PPCE5500Model` raises `LoadLatency` to 6.
- Dependencies/integration: another `ProcessorItineraries`/`SchedMachineModel` pair wired through CPU selection; depends on the shared `IIC_*` taxonomy defined elsewhere in the PowerPC backend.
- Risks/study notes: comments expose variability in repeat rate and latency; some branch/SPR ops move from simple/branch units to `CFX`, so later schedule tuning must preserve these unit choices.
