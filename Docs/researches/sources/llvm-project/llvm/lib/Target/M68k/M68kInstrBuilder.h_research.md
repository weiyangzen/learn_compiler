# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kInstrBuilder.h

Source group: `group-006526-2b570c5f78d1`
Grouped report: `Docs/researches/groups/group-006526-2b570c5f78d1_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrBuilder.h`
- Purpose: small C++ helper layer for building M68k machine instructions, especially stack/frame memory operands.
- Important symbols/configuration: `addOffset`, `addRegIndirectWithDisp`, `addFrameReference`, and `addMemOperand`. The latter two synthesize `MachineMemOperand`s using fixed-stack `MachinePointerInfo`, object size, and alignment from `MachineFrameInfo`.
- Dependencies: uses `MachineInstrBuilder`, `MachineFunction`, `MachineFrameInfo`, `MCInstrDesc`, and `MachineMemOperand`. Assumes the instruction already belongs to a basic block/function when querying parents.
- Integration role: provides convenient, typed helpers for post-isel / frame-lowering / pseudo-expansion code that needs to add M68k-style memory operands and memory side-effect metadata correctly.
- Risks: `addFrameReference` and `addMemOperand` duplicate almost the same MMO construction logic, so any future change to memory flags or pointer info must stay synchronized. Misuse before instruction insertion would break because parent links are dereferenced immediately.
- Study notes: this is utility code, not policy. It matters most when tracing how pseudo instructions or frame accesses become fully annotated machine instructions.
