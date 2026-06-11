# Research: sources/llvm-project/llvm/lib/Target/PowerPC/P10InstrResources.td

Source group: `group-006545-ed8b09264df2`
Grouped report: `Docs/researches/groups/group-006545-ed8b09264df2_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/P10InstrResources.td`
- Purpose: auto-generated TableGen scheduling/resource model fragment for POWER10, mapping visible instructions to `InstRW` resource/latency bundles.
- Important symbols/configuration: resources are expressed through `P10W_*` units (`BF`, `BR`, `CY`, `DF`, `DV`, `DX`, `F2`, `FX`, `LD`, `ST`, `PM`, `MM`, `MU`, `SX`, `vMU`) plus dispatch tags like `P10W_DISP_ANY`, `P10W_DISP_EVEN`, `P10W_DISP_PAIR`; many instructions have special cracked/expanded forms with multi-resource sequences.
- Dependencies: TableGen instruction names from PPC instruction definitions and scheduling resource definitions declared elsewhere.
- Integration role: feeds the POWER10 `SchedModel`, affecting machine scheduling, latency modeling, and throughput decisions for codegen.
- Risks: the file is generated, so local hand edits are wrong by design; correctness depends on consistent instruction naming across TableGen sources. Multi-piece encodings such as prefixed loads/stores, branch+TOC pseudos, and cracked record forms are easy places for model drift.
- Study notes: visible mappings show POWER10 modeling is explicit and granular, including branch-call pseudos, MMA ops, prefixed loads/stores, hash/ROP-protection instructions, and cracked variants that separate ALU/load/store pieces.
