# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZCallingConv.h

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZCallingConv.h`
Purpose: C++ custom calling-convention helpers used from TableGen CC descriptions. Important symbols: `CC_SystemZ_I128Indirect` handles legalized split `i128` via a single indirect pointer location, `CC_XPLINK64_Pointer` widens pointers to `i64`, `CC_XPLINK64_Shadow_Reg` burns shadow GPR slots for FP/vector fixed args, `CC_XPLINK64_Allocate128BitVararg` manages special vararg passing, and error handlers abort unsupported cases. Dependencies/integration: uses `CCState`, `CCValAssign`, `SystemZSubtarget`, and register arrays from `SystemZCallingConv.cpp`. Risks/study notes: these routines encode subtle ABI rules, especially XPLINK register shadowing and split-argument handling; mistakes would surface as cross-language/caller-callee mismatches.
