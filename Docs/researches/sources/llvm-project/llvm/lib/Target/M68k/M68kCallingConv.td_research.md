# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kCallingConv.td

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kCallingConv.td`
- Purpose: TableGen calling-convention definitions for M68k args, returns, and CSR sets.
- Important configuration: `RetCC_M68k_{C,Fast}`, `CC_M68k_{Common,Fast,C}`, root `CC_M68k`, `CSR_NoRegs`, `CSR_STD`.
- Dependencies: `M68kSubtarget` via `CCIfSubtarget`, custom assigner `CC_M68k_Any_AssignToReg`.
- Integration role: declarative ABI policy consumed by DAG and GlobalISel lowering.
- Risks: comments contain TODO/FIXME around SysV conformance, `sret`, and nest handling, so ABI support should be treated as provisional.
