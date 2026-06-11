# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVExpandAtomicPseudoInsts.cpp

Source group: `group-006562-c820228d75a7`
Grouped report: `Docs/researches/groups/group-006562-c820228d75a7_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVExpandAtomicPseudoInsts.cpp`
- Purpose: expands atomic pseudo instructions into explicit LR/SC control-flow loops as late as possible to preserve forward-progress constraints.
- Important symbols: `RISCVExpandAtomicPseudo`, `expandAtomicBinOp`, `expandAtomicMinMaxOp`, `expandAtomicCmpXchg`, helper opcode selectors `getLRForRMW*`/`getSCForRMW*`, and masked-merge helpers.
- Dependencies: `RISCVInstrInfo`, `RISCVSubtarget`, `MachineBasicBlock` surgery, `MachineInstrBuilder`, `LivePhysRegs`, atomic orderings/binops.
- Integration role: lowers pseudo atomics into concrete machine CFG patterns with ordering-aware LR/SC opcodes, optional masked update sequences, and successor/live-in maintenance.
- Risks: very CFG-sensitive; the pass creates/splits blocks, splices remaining instructions, and recomputes live-ins. Ordering selection depends on `Ztso`. Masked ops are only supported for 32-bit paths. The debug-only size assert relies on pseudo `Size` metadata being exact.
- Study notes: `tryToFoldBNEOnCmpXchgResult` is a useful local peephole that absorbs a following compare-result branch into the generated cmpxchg loop head. Min/max has a special fast path using `MIN/MAX` inside permissive LR/SC loops when `Zbb` is available.
