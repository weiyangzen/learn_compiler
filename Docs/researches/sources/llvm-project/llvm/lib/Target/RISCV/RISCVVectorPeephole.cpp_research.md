# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVVectorPeephole.cpp

Source group: `group-006578-f79d87ec7df7`
Grouped report: `Docs/researches/groups/group-006578-f79d87ec7df7_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVVectorPeephole.cpp`
- Purpose: post-isel `MachineFunctionPass` that canonicalizes and folds RVV pseudos, especially masks, `vmv/vmerge`, AVL-to-VLMAX, and whole-register load/store forms.
- Key symbols: `convertToVLMAX`, `convertToWholeRegister`, `convertToUnmasked`, `convertAllOnesVMergeToVMv`, `convertSameMaskVMergeToVMv`, `foldUndefPassthruVMV_V_V`, `foldVMV_V_V`, `foldVMergeToMask`, plus helpers like `hasSameEEW`, `isAllOnesMask`, `ensureDominates`, `lookThruCopies`.
- Dependencies/integration: relies on `RISCV::getMaskedPseudoInfo`, `RISCVII` operand numbering/policy helpers, `MachineRegisterInfo`, `TargetInstrInfo`, `RISCVSubtarget`, and SSA machine properties; it runs over each MBB twice, first folding `vmerge` into masked producers, then applying other simplifications.
- Risks/study notes: many transforms are correctness-sensitive around VL ordering, EEW/SEW matching, passthru semantics, tail/mask policy bits, and dominance/movability; several paths mutate operands and reg classes in place, so this file is central for understanding RVV pseudo normalization before later lowering.
