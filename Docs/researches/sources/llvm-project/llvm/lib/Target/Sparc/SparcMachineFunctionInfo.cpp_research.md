# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcMachineFunctionInfo.cpp

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcMachineFunctionInfo.cpp`
Purpose: out-of-line definitions for SPARC per-function machine info.

Important symbols/configuration: `anchor()` forces a vtable anchor; `clone` forwards to `DestMF.cloneInfo<SparcMachineFunctionInfo>(*this)`.

Dependencies/integration: pairs with `SparcMachineFunctionInfo.h` and plugs into `SparcTargetMachine::createMachineFunctionInfo`. Cloning matters for MIR duplication and passes that copy machine functions.

Risks: minimal logic here; correctness depends on the header fields being trivially copyable/valid under default clone semantics.

Study notes: this file is only the ownership/lifetime glue; the real semantics are in the header fields and users elsewhere.
