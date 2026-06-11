# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoVSDPatterns.td

Source group: `group-006569-9dfd9a77f753`
Grouped report: `Docs/researches/groups/group-006569-9dfd9a77f753_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoVSDPatterns.td`

- Purpose: TableGen pattern library that lowers generic SelectionDAG vector operations to RISC-V RVV pseudo-instructions for the non-explicit-VL path. It covers unit-stride loads/stores, integer/fp arithmetic, compares, widening/narrowing conversions, mask logic, merges, reductions-by-idiom, and scalar extract.
- Important symbols/configuration:
  - `rvv_vmnot` and `rvv_vmnot_op` encode mask-not idioms via `xor` with `riscv_vmset_vl`.
  - Reusable pattern classes drive most coverage: `VPatBinarySDNode_*`, `VPatBinaryFPSDNode_*`, `VPatIntegerSetCCSDNode_*`, `VPatExtendSDNode_V`, `VPatConvert*`, `VPatWiden*`, `VPatAVGADD_VV_VX_RM`.
  - Pattern emission is heavily parameterized by `VTypeInfo`/`LMULInfo` fields like `SEW`, `Log2SEW`, `LMul.MX`, `AVL`, `RegClass`, and by predicates from `GetVTypePredicates`.
  - `FRM_DYN` is threaded into FP and conversion pseudos to mean “no rounding mode change” for `RISCVInsertReadWriteCSR`.
  - `isSEWAware` toggles pseudo name selection between `..._MX` and `..._MX_E<SEW>`.
- Dependencies:
  - Explicitly included from and dependent on `RISCVInstrInfoVPseudos.td`; all `Pseudo*` instruction names are resolved there via `!cast<Instruction>`.
  - Relies on many predeclared type/predicate lists and helper nodes visible by name here: `AllIntegerVectors`, `AllFloatAndBF16Vectors`, `AllWidenable*`, `SplatPat*`, `riscv_fpextend_vl_*`, `riscv_trunc_vector_vl`, `riscv_vmv_v_x_vl`, `true_mask`.
- Integration role:
  - This file is the bulk mapper from generic DAG shapes like `add`, `setcc`, `fma`, `load/store`, `fcopysign`, `extractelt` into RVV pseudos with encoded AVL/SEW/tail-mask policy operands.
  - It also encodes legalization/canonicalization preferences, e.g. `sub` with small immediates mapped to `vadd.vi`, shift-by-1 mapped to add, special handling for reversed-subtract and mask-not forms.
- Risks:
  - Large macro surface means naming mismatches in pseudo strings or predicate lists silently break coverage.
  - Many patterns depend on exact DAG shape and one-use helpers (`*_oneuse`, `sameuser`), so DAGCombiner changes can affect matchability.
  - BF16 support is split across normal and `_ALT` pseudos with extension predicates like `HasStdExtZvfbfwma`/`HasVInstructionsBF16`; these paths are easy to regress.
  - Tail/mask policy selection (`TA_MA`, `TAIL_AGNOSTIC`) is encoded per pattern, so incorrect reuse can change architectural semantics.
- Study notes:
  - Read this as a pattern generator, not algorithmic code: start from a representative family like `VPatBinarySDNode_VV_VX_VI`, then inspect where `defm` instantiates it.
  - The most semantic density is in special-case idioms: widening add/sub via extends, FMA sign variants, compare operand swapping, and mask logic canonicalization.
