# Research: sources/llvm-project/llvm/unittests/Target/VE/CMakeLists.txt

Source group: `group-007265-df819e1f8606`
Grouped report: `Docs/researches/groups/group-007265-df819e1f8606_research.md`

## `sources/llvm-project/llvm/unittests/Target/VE/CMakeLists.txt`
Purpose: defines VE backend unit tests. Important configuration: VE include dirs, link components spanning VE backend libs plus CodeGen/GlobalISel/Instrumentation/MC/SelectionDAG, and a single source `MachineInstrTest.cpp`. Integration role: wires opcode metadata tests into the VE target test suite. Study note: inclusion of both GlobalISel and SelectionDAG suggests the target test target can absorb broader backend coverage later, even though current file scope is narrow.
