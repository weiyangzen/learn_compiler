# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchFloat32InstrInfo.td

Source group: `group-006520-d6115f0e5cf1`
Grouped report: `Docs/researches/groups/group-006520-d6115f0e5cf1_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchFloat32InstrInfo.td`
TableGen description of single-precision floating-point instructions, custom LoongArch FP DAG nodes, pseudos, and selection patterns. It defines the `HasBasicF` instruction set (`FADD_S`, `FCMP_*_S`, `FLD_S`, `BCEQZ`, `MOVGR2FR_W`, `SET_CFR_{FALSE,TRUE}`, `PseudoCopyCFR`, etc.), then maps generic DAG operations and LoongArch-specific nodes onto those instructions, with LA32/LA64-specific transfer/conversion patterns and `HasFrecipe` approximate reciprocal support. Integration role is both encoding and instruction-selection spec; risks are pattern density and subtle ABI/mode distinctions, especially around FPR/GPR moves and CFR pseudo handling.
