# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaInstrInfo.cpp

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaInstrInfo.cpp`
- Implements `TargetInstrInfo` behavior: stack slot recognition, stack-pointer adjustment, physreg copies, load/store opcode choice, immediate materialization, and branch analysis/insertion/relaxation helpers.
- Important symbols:
  - `adjustStackPtr` uses `ADDI` when possible, otherwise `loadImmediate` + `ADD`, then `MOVSP` or `OR` depending on ABI.
  - `loadImmediate` selects `MOVI`, `ADDMI`, or `L32R` constant-pool load.
  - Branch utilities: `reverseBranchCondition`, `getBranchDestBlock`, `isBranchOffsetInRange`, `analyzeBranch`, `insertBranch`, `insertIndirectBranch`, `insertConstBranchAtInst`, `isBranch`.
- Dependencies: generated `XtensaGenInstrInfo.inc`, `XtensaMachineFunctionInfo`, `MachineConstantPool`, `RegisterScavenger`.
- Integration role: executable policy layer for frame lowering, branch relaxation, and generic LLVM branch/PEI passes.
- Risks:
  - `loadImmediate` uses `Align(2U)` for 32-bit constant-pool constants, which is notable for a 32-bit load path.
  - `insertIndirectBranch` relies on scratch-slot setup from frame lowering and can fatal if estimation was too small.
  - Branch analysis assumes recognizable terminators and can only handle certain branch shapes.
- Study notes: pair with `XtensaInstrInfo.td` to map opcode semantics to helper logic; `insertIndirectBranch` is especially important for large functions/relaxation.
