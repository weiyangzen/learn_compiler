# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kInstrInfo.cpp

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrInfo.cpp`
Implements core `TargetInstrInfo` behavior: branch analysis/insertion/removal, pseudo expansion, physical-register copies, stack slot load/store selection, and PIC global-base setup. Important routines are `AnalyzeBranchImpl`, `ExpandMOVI`, `ExpandMOVSZX_*`, `ExpandMOVEM`, `copyPhysReg`, and the `M68kGlobalBaseReg` pass that materializes `LEA32q _GLOBAL_OFFSET_TABLE_@GOTPCREL`. Dependencies span generated opcodes, `M68kRegisterInfo`, `M68kMachineFunctionInfo`, MC target flags, and LLVM machine IR utilities; risks include many `assert`/`unreachable` paths, regex-based operand legality checks tied to opcode names, and several TODO/FIXME comments around sizes, CCR handling, and code-size accounting.
