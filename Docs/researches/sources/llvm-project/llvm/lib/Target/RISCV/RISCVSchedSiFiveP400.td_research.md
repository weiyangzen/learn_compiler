# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedSiFiveP400.td

Source group: `group-006574-553f6b7ee259`
Grouped report: `Docs/researches/groups/group-006574-553f6b7ee259_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedSiFiveP400.td`
- Purpose: schedule model for SiFive P400, including scalar pipelines, RVV, and a notable amount of vector crypto scheduling.
- Important symbols/configuration: `SiFiveP400Model` is 3-issue with a 96-entry buffer, `LoadLatency = 4`, `MispredictPenalty = 9`, `CompleteModel = false`. The file fixes `SiFiveP400VLEN = 128` and derives many vector costs from LMUL and VLMAX via helpers like `SiFiveP400GetLMulCycles`, `SiFiveP400GetVLMAX`, `SiFiveP400StridedLdStLatency`, `SiFiveP400SegmentedLdStCycles`, and reduction helper classes.
- Resource design: scalar side has three integer queues, one FP queue, one load, one store, plus serialized div resources. Vector side is simpler than SiFive7: `SiFiveP400VEXQ0`, `VLD`, `VST`, `VDiv`, and `VFloatDiv`, with most vector execution funneled through `VEXQ0`.
- Integration role: provides detailed `WriteRes`/`ReadAdvance` for scalar base ISA, RVV chapters 6-17, and vector crypto subsets (`Zvbb`, `Zvbc`, `Zvkb`, `Zvkg`, `Zvknh*`, `Zvkned`, `Zvksed`). This file is the only one in the set with extensive vector crypto schedule coverage.
- Dependencies: depends on shared LMUL/SEW scheduling generators and sets (`SchedMxList*`, `SchedSEWSet`, `LMULWriteResMX`, `LMULSEWWriteResMXSEW`, `LMULReadAdvance*`, `UnsupportedSched*`). Crypto write/read identifiers are defined elsewhere.
- Risks: many vector timings are empirical/approximate, with comments citing llvm-exegesis-derived formulas for reductions and “worst case” micro-op counts for vector div/sqrt. Unsupported markers still disable some extensions (`Q`, `Zabha`, `Zbc`, `Zbkb`, `Zbkx`, `SFB`, `Zfa`, `Xsf`) despite crypto-related support blocks, so naming overlap between scalar/vector crypto extensions needs attention.
- Study notes: split study into three zones: scalar core, generic RVV, then vector crypto. The gather/slide sections use separate “simple” vs “complex” LMUL regimes, which is an implementation pattern worth reusing if adding more LMUL-sensitive ops.
