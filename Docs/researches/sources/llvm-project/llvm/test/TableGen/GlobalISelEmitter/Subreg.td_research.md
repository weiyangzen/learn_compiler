# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/Subreg.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/Subreg.td`
Purpose: broad subregister import suite for `INSERT_SUBREG`, `EXTRACT_SUBREG`, `SUBREG_TO_REG`, complex-pattern suboperand extracts, nested subinstructions, and RC inference across allocatable/unallocatable superclasses. Important symbols are `SRegs/DRegs/ERegs/SuperDRegs`, `gi_complex`, `SOME_INSN*`, and `SUBSOME_INSN*`; main risks are wrong super/sub RC inference, using overly generic constrain helpers, and mishandling subreg renderers on complex operands.
