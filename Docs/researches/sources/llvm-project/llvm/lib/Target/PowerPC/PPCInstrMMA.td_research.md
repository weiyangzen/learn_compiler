# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrMMA.td

Source group: `group-006553-044e60b221ac`
Grouped report: `Docs/researches/groups/group-006553-044e60b221ac_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrMMA.td`

- Purpose: defines PowerPC MMA accumulator instructions, their masked/prefixed variants, future-ISA `wacc` forms, spill/restore pseudos, and SelectionDAG patterns that lower MMA intrinsics and accumulator build/extract nodes to concrete instructions.
- Important symbols:
  - Multiclasses like `ACC_UM_XOEO`, `ACC_UM_M844_XOEO`, `ACC_UM_M244_XO46`, `ACC_NEG_UM_M244_XOM84C`, `ACC_NEG_UM_M44_XOM84C`, `ACC_NEG_UM_M42_XOM84C` generate whole instruction families from one opcode/XO template.
  - Base instructions/pseudos: `XXMFACC`, `XXMTACC`, `XXSETACCZ`, `DMXXSETACCZ`, `XVI8GER4SPP`, `SPILL_*`, `RESTORE_*`, `BUILD_UACC`, `KILL_PAIR`.
  - Helper dags `ConcatsMMA` and `Extracts` describe how four VSX registers become a `v512i1` accumulator and how lanes are extracted back.
- Dependencies visible here:
  - Heavily depends on instruction formats and SDNodes defined elsewhere in the subset, especially `XForm_AT3`, `XX3Form_AT3_XAB6`, `MMIRR_*`, `PPCAccBuild`, `PPCxxmfacc`, `RCCp`, and register classes like `acc`, `wacc`, `uacc`, `vsrpevenrc`, `vsrc`.
  - Predicate gating is central: `MMA`, `PrefixInstrs`, `IsNotISAFuture`, `IsISAFuture`.
- Integration role:
  - Bridges frontend/backend MMA intrinsics such as `int_ppc_mma_xvf16ger2*`, `int_ppc_mma_pmxvf32ger*`, `int_ppc_mma_assemble_acc` to exact encodings.
  - Encodes the architectural split between legacy accumulator overlap behavior and future CPUs where `wacc`/DMR handling changes.
- Risks:
  - Large macro expansion surface means small XO/mask mistakes replicate across many instructions.
  - The future/non-future split is easy to desynchronize because nearly every family has paired `acc` and `wacc` definitions.
  - Register constraints are semantically important: early-clobber vs tied operands affect RA correctness and copy pressure.
  - Mask-width-specific prefixed forms (`u8imm`, `u4imm`, `u2imm`) must match the exact `MMIRR_*` format or encoding/asm text will drift.
- Study notes:
  - Read this file as three layers: instruction-family generators, standalone accumulator move/zero/spill ops, then intrinsic/pattern lowering.
  - The mnemonic suffixes encode behavior compactly: `PP` accumulating, `PN/NP/NN` operand negation modes, `PM*` prefixed masked forms, `W*` future `wacc` forms.
  - `v512i1` is the accumulator value type throughout pattern matching.
