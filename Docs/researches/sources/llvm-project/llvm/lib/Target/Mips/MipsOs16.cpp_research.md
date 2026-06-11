# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsOs16.cpp

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsOs16.cpp`
Implements a module pass that tags functions as `mips16` or `nomips16` based on a simple floating-point usage scan or a user-supplied `mips32-function-mask`. Key helpers are `needsFPFromSig` and `needsFP`; integration-wise this is an IR-level attribute-setting pass that influences later subtarget/codegen selection, while visible risks are that `modified` is never set true despite attribute mutation and `needsFP` blindly dereferences `getCalledFunction()` for direct-call detection, which is unsafe for indirect calls.
