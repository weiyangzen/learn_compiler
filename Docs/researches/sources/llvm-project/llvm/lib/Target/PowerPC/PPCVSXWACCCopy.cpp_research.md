# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCVSXWACCCopy.cpp

Source group: `group-006558-33c65b9a3548`
Grouped report: `Docs/researches/groups/group-006558-33c65b9a3548_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCVSXWACCCopy.cpp`
Defines a machine pass that legalizes copies between VSX registers and partially overlapping register classes, and also folds a specific two-copy WACC high-half pattern.

Important symbols/configuration:
- Pass class: `PPCVSXWACCCopy : MachineFunctionPass`.
- Helper predicates classify registers into `VSRC`, `VRRC`, `F8RC`, `VSFRC`, `VSSRC`.
- `processBlock` handles three rewrite classes:
  - non-VSX -> VSX full copy becomes `SUBREG_TO_REG` into a `VSLRC` virtual register,
  - VSX -> non-VSX full copy becomes copy to `VSLRC` plus subregister extraction,
  - `WACCRC` -> `WACC_HIRC` copy chains are bypassed to copy directly from `DMRRC.sub_wacc_hi`.

Dependencies:
- Uses `MachineFunctionPass`, `MachineInstrBuilder`, `MachineRegisterInfo`, and PPC register classes/subregister indices.
- Enabled only when subtarget has VSX.

Integration role:
- Sits in machine codegen as a legality/normalization pass for register copies that cannot remain as naive full-register copies because of overlapping register-file semantics.
- Also performs a small peephole on WACC high-half propagation.

Risks:
- Assertions assume only specific source/destination classes are involved; unexpected classes would fail hard in debug builds.
- The pass rewrites within a block while iterating; it relies on inserted instructions not invalidating the traversal pattern.
- No explicit analysis preservation beyond default.

Study notes:
- `VSLRCRegClass` is the bridge class used to express safe subregister movement between VSX and scalar-like overlapping classes.
- The WACC optimization is narrowly pattern-matched and only triggers when the source copy is unique and references `sub_wacc_hi`.
