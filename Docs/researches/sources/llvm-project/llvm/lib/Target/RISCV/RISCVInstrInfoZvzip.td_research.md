# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZvzip.td

Source group: `group-006572-56536dd05a32`
Grouped report: `Docs/researches/groups/group-006572-56536dd05a32_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZvzip.td`
- Purpose: TableGen support for `Zvzip` structured-data reordering instructions and their pseudo/pattern layers.
- Important symbols: real ops `VZIP_VV`, `VUNZIPE_V`, `VUNZIPO_V`, `VPAIRE_VV`, `VPAIRO_VV`; type map `AllZvzipVectors`; pseudo families `VPseudoVZIP`, `VPseudoVUNZIP`; custom VL SDNodes `vpaire_vl`, `vpairo_vl`, `vzip_vl`.
- Dependencies/config: gated by `HasStdExtZvzip`; uses widening/earlyclobber constraints (`WidenV`, `VS2Constraint`, `Vrgather`) and shared RVV pattern helpers such as `VPatBinaryW_VV`, `VPatUnaryNoMask`, `VPatBinaryVL_V`.
- Integration role: bridges scalar TableGen instruction defs to intrinsic lowering and VL-aware DAG nodes for zip/unzip/pair operations across integer and FP/BF16 vector types.
- Risks/study notes: unzip works from wider input to narrower output, so the `VTypeInfoToWide` table is used “in reverse” compared with many widening ops; masked unzip support exists, but `vzip`/`vpair*` use custom VL nodes instead of simple intrinsic-only coverage.
