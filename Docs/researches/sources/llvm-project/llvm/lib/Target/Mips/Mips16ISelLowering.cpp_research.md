# Research: sources/llvm-project/llvm/lib/Target/Mips/Mips16ISelLowering.cpp

Source group: `group-006531-7dfbfbd74aa5`
Grouped report: `Docs/researches/groups/group-006531-7dfbfbd74aa5_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16ISelLowering.cpp`
- Purpose: Mips16-specific target lowering customization, especially for atomics, conditional pseudo expansion, and hard-float call helper selection.
- Important symbols/configuration: constructor actions (`LibCall` for many atomics, `Expand` for `ROTR`/`BSWAP`), `DontExpandCondPseudos16` flag, helper tables `Mips16IntrinsicHelper`, `getMips16HelperFunctionStubNumber`, `getMips16HelperFunction`, `getOpndList`, and custom inserters `emitSel16`/`emitSelT16`/`emitSeliT16` plus `emitFEXT_*`.
- Dependencies: uses `Mips16HardFloatInfo`, `MipsMachineFunction`, `MipsTargetMachine`, generic lowering hooks, and many Mips16 pseudo opcodes.
- Integration role: shapes lowering decisions that cannot be expressed purely in TableGen, including hard-float stub routing and expansion of conditional select/test pseudos into explicit CFG and compare/branch sequences.
- Risks: hard-float helper selection is table/name based and intentionally mirrors GCC conventions; custom inserters mutate CFG by splicing blocks and PHIs, so correctness depends on exact operand ordering in the pseudos; tail-call optimization is unconditionally disabled.
- Study notes: there are two distinct concerns here: ABI helper routing in `getOpndList`, and pseudo expansion in `EmitInstrWithCustomInserter`. Read them separately.
