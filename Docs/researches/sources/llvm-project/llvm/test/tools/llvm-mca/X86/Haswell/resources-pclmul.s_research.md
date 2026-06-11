# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-pclmul.s

Source group: `group-007114-c26b1298abf6`
Grouped report: `Docs/researches/groups/group-007114-c26b1298abf6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-pclmul.s`
Purpose: validates Haswell modeling for `pclmulqdq` register and memory-source forms with an immediate selector `$11`. Important symbols are the immediate lane selector and checks showing this as a multi-uOp, high-latency crypto-style instruction (`3` uOps/`11` cycles register form). Dependencies are the CLMUL instruction definitions plus `llvm-mca`/FileCheck and Haswell scheduling data. Risks: only one immediate is tested, and polynomial-multiply semantics are outside the scope. Study notes: register form uses ports 0 and 5 heavily; memory form adds a standard load uOp and +6 latency.
