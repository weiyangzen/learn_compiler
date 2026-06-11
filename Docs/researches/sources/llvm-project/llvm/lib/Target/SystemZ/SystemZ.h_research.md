# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZ.h

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZ.h`
Purpose: top-level backend interface and shared architectural constants. Important symbols: condition-code masks for comparisons/arithmetic/logical ops, TBEGIN/TEND/TM/TDC masks, vector width constants, immediate-fitting helpers (`isImmLL`, `isImmLH`, etc.), and pass factory declarations. Dependencies/integration: included by optimization/legalization passes such as compare elimination and by broader backend code that needs condition semantics or helper predicates. Risks/study notes: these masks are semantic glue between instruction flags, branch lowering, and peephole passes; wrong values would miscompile control flow.
