# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCCallingConv.h

Source group: `group-006546-975df2f114e5`
Grouped report: `Docs/researches/groups/group-006546-975df2f114e5_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCCallingConv.h`
- Purpose: declaration header for PowerPC calling-convention lowering entry points used by generated and hand-written backend code.
- Important symbols/configuration: exposes return CC functions (`RetCC_PPC`, `RetCC_PPC64_ELF_FIS`, `RetCC_PPC_Cold`) and argument CC functions (`CC_PPC32_SVR4`, `CC_PPC64_ELF`, `CC_PPC64_ELF_FIS`, `CC_PPC32_SVR4_ByVal`, `CC_PPC32_SVR4_VarArg`).
- Dependencies: `CallingConvLower.h` and `llvm/IR/CallingConv.h`.
- Integration role: the stable interface between `PPCCallingConv.cpp`/generated `PPCGenCallingConv.inc` and the rest of the PPC lowering pipeline.
- Risks: low on its own, but the prototypes must stay signature-compatible with what TableGen emits and with callers in SelectionDAG/FastISel paths.
- Study notes: use it as an index of the public calling-convention hooks, not as a source of behavior.
