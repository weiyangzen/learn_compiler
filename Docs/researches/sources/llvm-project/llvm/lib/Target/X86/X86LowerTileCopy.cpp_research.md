# Research: sources/llvm-project/llvm/lib/Target/X86/X86LowerTileCopy.cpp

Source group: `group-006626-3189ce9d0005`
Grouped report: `Docs/researches/groups/group-006626-3189ce9d0005_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86LowerTileCopy.cpp`

- Purpose: lowers machine-level tile-to-tile `COPY` because the ISA has no direct tile copy instruction. The replacement is tile store to a stack slot followed by tile load into the destination tile register.
- Important symbols: `lowerTileCopy()` is the core. It only runs when `X86MachineFunctionInfo::getAMXProgModel()` is `ManagedRA`, scans blocks backward with `LiveRegUnits`, allocates a tile spill slot, chooses a free `GR64` register for stride when possible, and emits `TILESTORED` + `TILELOADD` (or EVEX variants with EGPR support).
- Dependencies: `LiveRegUnits` provides local register availability, `MachineFrameInfo` creates spill objects, and `X86InstrBuilder` helpers wire frame references and address operands.
- Integration role: this is a late machine pass, intended by comment to run after copy propagation and before prolog/epilog insertion so it can still create frame objects. Both legacy and new PM wrappers are present.
- Risks: stride is hard-coded to `64`, every lowered tile copy allocates at least one new stack slot, and if no free GPR exists the pass spills/restores `RAX` through an extra stack slot. This is functional but can expand frame size and instruction count quickly in copy-heavy MIR.
- Study notes: only copies where both operands are in `X86::TILERegClass` are rewritten. Backward scanning plus `addLiveOuts()` makes the scratch-register choice block-local but liveness-aware enough for this expansion.
