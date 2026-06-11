# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceRegisterUses.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceRegisterUses.cpp`
MIR pass that removes or undef-marks register uses. It skips generic pre-isel opcodes, preserves reserved physical registers, and removes optional implicit operands entirely when possible; otherwise it marks required operands `undef`. Dependencies are `MachineRegisterInfo` and instruction descriptor metadata. Risk: generic instructions reject undef operands, which is why those opcodes are excluded up front.
