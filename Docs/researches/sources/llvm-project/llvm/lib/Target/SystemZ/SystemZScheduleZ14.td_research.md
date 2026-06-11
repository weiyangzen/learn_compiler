# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZ14.td

Source group: `group-006596-5b66bd2c4b9b`
Grouped report: `Docs/researches/groups/group-006596-5b66bd2c4b9b_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZ14.td`

Purpose: TableGen machine-scheduling model for the SystemZ z14 CPU. It drives post-RA scheduling and instruction-cost heuristics by assigning decoder grouping, latency, and execution resources to regex-matched instruction names.

Important symbols/configuration:
- `Z14Model : SchedMachineModel` sets `UnsupportedFeatures = Arch12UnsupportedFeatures.List`, `IssueWidth = 6`, `MicroOpBufferSize = 60`, `LoadLatency = 1`, `PostRAScheduler = 1`, `MispredictPenalty = 20`.
- Decoder/grouping writes: `NormalGr`, `BeginGroup`, `EndGroup`, `Cracked`, `GroupAlone`, `GroupAlone2`, `GroupAlone3`.
- Latency helpers: `ReadAdvance<RegReadAdv, 4>`, `LSULatency` with `Latency = 4`, and generated `WLat1`..`WLat30`.
- Resources: `Z14_FXaUnit`, `Z14_FXbUnit`, `Z14_LSUnit`, `Z14_VecUnit`, blocking `Z14_VecFPdUnit`, `Z14_VBUnit`, `Z14_MCD`; exported via `WriteRes` names like `FXa`, `FXb`, `LSU`, `VecBF`, `VecDF`, `VecDFX`, `VecMul`, `VecStr`, `VecXsPm`, `VecFPd`, `VBU`, `MCD`.

Dependencies:
- LLVM TableGen scheduling constructs: `SchedMachineModel`, `ProcResource`, `WriteRes`, `ReadAdvance`, `InstRW`, `SchedWrite`, `instregex`, `!cast`.
- Visible coupling to external feature lists and predeclared `SchedWrite` names such as `WLat1LSU`, `WLat2LSU`, `VecDF2`, `FXa2`, etc., which must exist elsewhere in the SystemZ backend.

Integration role:
- Central per-CPU schedule database for SystemZ backend instruction selection aftermath: maps mnemonic regexes to execution resources for integer, branch, load/store, atomic, FP/HFP/DFP, vector, and privileged/system instructions.
- Uses regex coverage rather than per-op explicit entries, so one rule often covers instruction families and asm/pseudo spellings.

Risks:
- Regex overlap/order sensitivity can silently reclassify instructions if names evolve.
- Many privileged/string/assist instructions are approximated with coarse `WLat30`/`MCD`, so cost modeling is intentionally blunt.
- `LoadLatency = 1` is not the effective load model here; `LSULatency = 4` and `WLat*LSU` do the real work, which is easy to miss.
- Pseudo exclusions are comment-based; new pseudos expanded later than expected would need explicit modeling.

Study notes:
- Read top-down: model constants, grouping rules, generated latency/resource aliases, then `InstRW` categories.
- z14 is the baseline in this subset: no combined logical `*RK` ops, no `MVCRL`, no newer vector byte-swap/string/NNP additions visible in later files.
- `MCD` marks long/complex instructions that also force standalone decoder grouping.
