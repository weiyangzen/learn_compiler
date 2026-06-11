# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoVVLPatterns.td

Source group: `group-006569-9dfd9a77f753`
Grouped report: `Docs/researches/groups/group-006569-9dfd9a77f753_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoVVLPatterns.td`

- Purpose: Defines RVV custom VL-aware SDNodes and the matching TableGen patterns that lower masked/passthru/explicit-VL DAG operations to RVV pseudo-instructions. This is the explicit-VL counterpart to the simpler SD patterns file.
- Important symbols/configuration:
  - Custom nodes define the contract for explicit VL lowering: `riscv_*_vl`, `riscv_setcc_vl`, `riscv_vmerge_vl`, `riscv_vmset_vl`, `riscv_vrgather_*_vl`, `riscv_slide*`, `riscv_vid_vl`, tuple insert/extract, split-i64 splat, reductions.
  - Type profiles (`SDT_RISCV*`) are central: they encode passthru, mask, rounding-mode, widening/narrowing, and strict-FP chain shapes.
  - Pattern fragments unify strict/non-strict FP nodes: `any_riscv_fadd_vl`, `any_riscv_vfmadd_vl`, `any_riscv_fpround_vl`, etc.
  - Helper classes parallel the non-VL file but add passthru/mask/VL handling: `VPatBinaryVL_*`, `VPatBinaryFPVL_*`, `VPatReductionVL*`, `VPatSlide*`, `VPatWiden*`.
  - `true_mask`, `riscv_vmnot_vl`, and `riscv_vmnot_vl_op` provide mask canonicalization for VL nodes.
- Dependencies:
  - Also included from `RISCVInstrInfoVPseudos.td` and resolves pseudo op names through `!cast<Instruction>`.
  - Depends on shared RVV type metadata and predicates such as `All*Vectors`, `GetVTypePredicates`, `LMULInfo`, `VLOpFrag`, `VMV0`, and many helper fragments (`SplatPat*`, `SplatFPOp`, `riscv_*_oneuse`).
  - Several nodes/patterns explicitly assume downstream handling elsewhere, e.g. `riscv_splat_vector_split_i64_vl` is “lowered before instruction selection”.
- Integration role:
  - This file is the interface between explicit-VL DAG formation and backend pseudo selection. Every node carries architectural policy details directly: passthru value, active mask, VL, and for some reductions/slides a tail/mask policy immediate.
  - It covers the same broad instruction families as the SD file, but in masked/VL-aware form, plus extra explicit-VL-only constructs such as reductions, gather/slide, `vid`, and strict-FP node variants.
- Risks:
  - Type-profile correctness is critical; small mistakes in operand numbering or element-width relations would invalidate many patterns at once.
  - There is significant duplication between strict/non-strict FP and scalar/vector variants, which raises maintenance risk for pseudo naming and policy consistency.
  - Match quality depends on special helper fragments like `riscv_or_vl_is_add_oneuse`, `riscv_fpextend_vl_sameuser`, and immediate splat selectors; optimizer changes can reduce coverage.
  - Policy semantics are split among `TAIL_AGNOSTIC`, `TA_MA`, `TU_MU`, `TA_MU`, and explicit `timm:$policy`; mismatches here are semantic bugs, not just codegen quality issues.
- Study notes:
  - First understand the SDNode signatures near the top; the rest of the file is mostly systematic instantiation of those node shapes into pseudos.
  - Compare one family end-to-end, such as `riscv_fadd_vl` -> `any_riscv_fadd_vl` -> `VPatBinaryFPVL_VV_VF_RM` -> `PseudoVFADD..._MASK`, to learn the layering.
  - The most backend-specific areas are reductions, gather/slide encodings, and the explicit mask-not/mask-logic patterns.
