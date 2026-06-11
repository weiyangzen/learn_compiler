# Research: sources/llvm-project/llvm/lib/Target/MSP430/MSP430InstrInfo.cpp

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430InstrInfo.cpp`
Runtime instruction-info helpers: emits stack-slot loads/stores, register copies, branch analysis/insertion/removal, condition reversal, and byte-size queries. It integrates with frame lowering, branch selection, and generic CodeGen passes; branch analysis is intentionally simple and only handles direct MSP430 branch forms.
