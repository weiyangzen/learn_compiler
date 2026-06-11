# Research: sources/llvm-project/llvm/lib/Target/VE/VVPNodes.def

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VVPNodes.def`
- Purpose: macro list defining the catalog and properties of VE `VVP_*` nodes.
- Important symbols/configuration: maps VP opcodes to VVP opcodes (`HANDLE_VP_TO_VVP`), registers packed-capable ops (`REGISTER_PACKED`), and identifies scalar reductions via `HANDLE_VVP_REDUCE_TO_SCALAR`; covers loads/stores, gathers/scatters, int/FP arithmetic, reductions, `SETCC`, and `SELECT`.
- Dependencies/integration: designed for repeated inclusion under different macro definitions to generate enums, mapping tables, and helper logic elsewhere.
- Risks/study notes: this file is declarative infrastructure, not code by itself; packed support is explicit per-op, which matters when tracing legalization decisions in `VVPISelLowering.cpp`.
