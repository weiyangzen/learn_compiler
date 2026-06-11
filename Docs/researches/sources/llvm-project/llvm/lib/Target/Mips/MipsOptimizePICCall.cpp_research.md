# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsOptimizePICCall.cpp

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsOptimizePICCall.cpp`
Optimizes PIC indirect calls by tracking dominated GOT-loaded function addresses in a scoped dominator-tree walk, optionally reusing a prior virtual register, deleting `$gp` operands on repeated calls, and canonicalizing call targets through `$t9`/`$t9_64`. Important symbols are `ScopedHT`, `isCallViaRegister`, `eraseGPOpnd`, `setCallTargetReg`, and hidden knobs `mips-load-target-from-got` / `mips-erase-gp-opnd`; the sharp edges are heavy dependence on exact call/load operand layouts, `llvm_unreachable` if `$gp` is missing when expected, and value identity keyed only by `Value`/`PseudoSourceValue`.
