# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCV.td

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCV.td`
Root TableGen description for the target. It includes feature/profile/register/schedule/calling-convention/instruction/register-bank/predicate/fusion/processor/counter definitions, defines `RISCVInstrInfo`, `RISCVAsmParser`, `RISCVAsmWriter`, remaps pseudo pointer operands, and finally declares `def RISCV : Target` with parser/writer lists and `AllowRegisterRenaming = 1`. Integration role is foundational code generation: most generated enums/tables used by the MC and codegen files originate from this include graph. Risk is indirect but large: structural changes here ripple into generated instruction info, predicates, printers, parsers, and schedulers.
