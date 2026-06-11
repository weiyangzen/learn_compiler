# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVPostRAExpandPseudoInsts.cpp

Source group: `group-006573-1a04bdb64304`
Grouped report: `Docs/researches/groups/group-006573-1a04bdb64304_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVPostRAExpandPseudoInsts.cpp`
- Purpose/integration: post-register-allocation `MachineFunctionPass` that lowers selected RISC-V pseudos before post-RA scheduling.
- Key symbols/config: `RISCVPostRAExpandPseudo`, handlers for `PseudoMovImm`, `PseudoMovAddr`, and `PseudoMERGE`; `transferImpOps()` preserves variable implicit operands during expansion.
- Core logic/deps: `expandMovImm()` delegates to `RISCVInstrInfo::movImm`; `expandMovAddr()` emits `LUI` + `ADDI`; `expandMERGE()` chooses `MVMN`, `MVM`, `MERGE`, or `ADDI`+`MERGE` depending on destination aliasing. Uses `MachineInstrBuilder`, `RISCVInstrInfo`, and MI kill/dead/renamable flags.
- Risks/study notes: pseudo lowering relies on exact operand conventions and alias checks (`dst == op1/op2/op3`). The extra-move path carefully preserves kill semantics; that is a likely regression point if operand layouts change.
