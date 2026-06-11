# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrInfo.h

Source group: `group-006587-dfc93624ce23`
Grouped report: `Docs/researches/groups/group-006587-dfc93624ce23_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrInfo.h`
- Purpose: declaration of the SPARC `TargetInstrInfo` implementation.
- Important symbols/configuration: `SPII` target flags, `SparcInstrInfo` state (`RI`, `Subtarget`), and overrides for stack-slot recognition, branch analysis/editing, physical copies, spill/reload emission, instruction sizing, compare optimization, global-base allocation, and post-RA pseudo expansion.
- Dependencies: `SparcRegisterInfo.h`, `TargetInstrInfo`, and generated `SparcGenInstrInfo.inc`.
- Integration role: API surface for machine-level SPARC behavior consumed by generic LLVM codegen passes.
- Risks: the header is compact, but many behaviors are target-critical and implemented entirely in the `.cpp`; readers can miss that compare optimization, stack-guard lowering, and branch offset validation all live here rather than in lowering.
- Study notes: use this file as the machine-pass counterpart to `SparcISelLowering.h`; together they separate DAG-level and MachineInstr-level responsibilities cleanly.
