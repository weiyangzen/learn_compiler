# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcCallingConv.td

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcCallingConv.td`
- Purpose: TableGen calling-convention definitions for SPARC 32-bit and 64-bit ABIs, plus callee-saved register sets.
- Important configuration: `CC_Sparc32`, `RetCC_Sparc32`, `CC_Sparc64`, `RetCC_Sparc64`, `CSR`, `RTCSR`. The file also contains detailed ABI commentary for 64-bit parameter-array/register-shadow behavior and frontend/backend responsibilities.
- Dependencies/integration: consumed by generated calling-convention tables used in lowering and return/argument assignment.
- Risks: several FIXME notes remain for `f128` and soft-float handling; 64-bit struct passing depends on IR attributes like `inreg`, `signext`, and frontend coercions being exactly correct.
- Study notes: the prose comments here are unusually valuable; they explain not just the rules, but why the IR is shaped the way the backend expects.
