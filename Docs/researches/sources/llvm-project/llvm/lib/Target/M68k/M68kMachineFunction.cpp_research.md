# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kMachineFunction.cpp

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kMachineFunction.cpp`
Only supplies the vtable anchor and `clone` implementation for `M68kMachineFunctionInfo`. The clone simply delegates to `DestMF.cloneInfo`, so backend-specific per-function state is expected to be trivially copyable. Minimal logic here means real semantics live in the header and in users such as frame lowering and global-base handling.
