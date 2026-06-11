# Research: sources/llvm-project/llvm/lib/Target/MSP430/TargetInfo/CMakeLists.txt

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/TargetInfo/CMakeLists.txt`
Build wiring for the minimal target-info component `LLVMMSP430Info`. It compiles `MSP430TargetInfo.cpp`, links `MC` and `Support`, and contributes to the `MSP430` LLVM component; this is the smallest build slice needed for target registration/discovery.
