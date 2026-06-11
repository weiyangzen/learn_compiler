# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVCombine.td

Source group: `group-006562-c820228d75a7`
Grouped report: `Docs/researches/groups/group-006562-c820228d75a7_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVCombine.td`
- Purpose: defines GlobalISel combiner pipelines and a custom post-legalization rule for folding FP-zero stores to integer zero stores.
- Important symbols: `RISCVPreLegalizerCombiner`, `RISCVO0PreLegalizerCombiner`, `fold_fp_zero_store`, `RISCVPostLegalizerCombiner`.
- Dependencies: GlobalISel combine infrastructure from `llvm/Target/GlobalISel/Combine.td`, plus backend C++ helpers `matchFoldFPZeroStore` and `applyFoldFPZeroStore`.
- Integration role: declarative hook point that wires backend-specific combines into the GlobalISel pipeline at pre- and post-legalization stages.
- Risks: the `.td` only declares the rule shape; correctness depends on the C++ matcher/applier staying aligned with register bank/legalization assumptions.
- Study notes: most combines listed in `RISCVPostLegalizerCombiner` are shared/common recipes; `fold_fp_zero_store` is the visible RISC-V-specific addition here.
