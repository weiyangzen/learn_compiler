# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-f16c.s

Source group: `group-007092-6d74f284e79b`
Grouped report: `Docs/researches/groups/group-007092-6d74f284e79b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-f16c.s`
- Purpose: regression test for F16C conversion instructions on BdVer2, including scalar-width effects via XMM/YMM and memory/store variants.
- Important symbols/configuration: covers `vcvtph2ps` and `vcvtps2ph` with XMM/YMM sources and register/load/store destinations. Register conversions are 2 or 4 uOps; memory-load forms rise to 3 or 7 uOps; store forms remain 3 or 4 uOps with lower latency 4.
- Dependencies/integration role: validates interaction between floating-point convert resources (`PdFPCVT`) and vector execution resources.
- Risks: mixed load/store and XMM/YMM variants make this file sensitive to both decoder/uOp modeling and vector-width splits. `vcvtps2ph` store forms also exercise store-resource accounting.
- Study notes: all forms consume `PdFPCVT`. YMM `vcvtps2ph` adds `PdFPFMA` pressure, while load forms add AGU/load pressure and store forms add `PdStore`.
