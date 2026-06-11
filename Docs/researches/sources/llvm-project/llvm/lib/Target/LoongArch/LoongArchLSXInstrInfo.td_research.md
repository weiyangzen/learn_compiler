# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchLSXInstrInfo.td

Source group: `group-006524-1b54ba144e7d`
Grouped report: `Docs/researches/groups/group-006524-1b54ba144e7d_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchLSXInstrInfo.td`
Purpose: main TableGen description for LSX SIMD support: custom SelectionDAG node types, instruction classes, concrete opcodes, pseudo-ops, pattern matching, and intrinsic lowering.
Important symbols/configuration: `SDT_LoongArch*` profiles define legal DAG operand/result shapes; `loongarch_*` SDNodes model custom ISD ops; `LSX*` classes wrap encoding formats; `Predicates = [HasExtLSX]` gates most definitions; many `PatFrag`/`ComplexPattern` helpers encode splats, immediates, and shuffle/bitmask idioms.
Dependencies: relies on register classes like `LSX128`, scalar classes `GPR`/`CFR`, format classes such as `Fmt3R_VVV`, helper functions like `selectVSplatImm*`, `LoongArchTargetLowering::isFPImmVLDILegal`, and generated instruction records `LAInst`.
Integration role: this is the selector/assembler contract for LSX, bridging LLVM DAG ops, intrinsics, pseudo-instructions, and final encoded instructions including loads/stores, vector ALU, FP vector ops, comparisons, shuffles, insert/extract, and special broadcasts.
Risks: correctness is spread across many hand-written patterns; immediate-width mismatches or overlapping patterns could silently select the wrong instruction. Custom inserter pseudos (`VecCond`, `PseudoVMSK*`, `PseudoCTPOP*`) depend on backend C++ expansion not shown here.
Study notes: read in layers: SDNodes and patfrags first, then instruction template classes, then opcode blocks, then generic `Pat*` multiclasses, then intrinsic mappings. The file also reveals where LSX semantics are specialized versus reused from generic DAG nodes.
