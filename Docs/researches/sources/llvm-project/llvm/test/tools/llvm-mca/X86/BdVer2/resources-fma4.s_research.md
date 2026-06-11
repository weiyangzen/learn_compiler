# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-fma4.s

Source group: `group-007092-6d74f284e79b`
Grouped report: `Docs/researches/groups/group-007092-6d74f284e79b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-fma4.s`
- Purpose: parallel regression coverage for AMD FMA4 encodings on BdVer2, including cases where either the first or second source is memory.
- Important symbols/configuration: tests `vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*`, and add-sub forms with 4 operands. Register XMM forms are 1 uOp, YMM forms 2 uOps; both memory-position variants are checked separately and share the same modeled cost.
- Dependencies/integration role: validates legacy AMD-specific FMA4 scheduling distinct from the FMA3 file above, while still using the same `llvm-mca` table format.
- Risks: because FMA4 allows memory in multiple source positions, operand-order handling is a regression point. Any scheduler change that distinguishes memory operand position would fail many checks here.
- Study notes: like FMA3, pressure concentrates on `PdFPFMA` and `PdFPU0-3`; memory-source variants add AGU/load pressure but no special-store behavior. The model treats the two memory placements equivalently.
