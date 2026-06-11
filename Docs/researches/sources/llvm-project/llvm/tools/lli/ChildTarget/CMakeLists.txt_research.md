# Research: sources/llvm-project/llvm/tools/lli/ChildTarget/CMakeLists.txt

Source group: `group-007197-769ccc9c4249`
Grouped report: `Docs/researches/groups/group-007197-769ccc9c4249_research.md`

## `sources/llvm-project/llvm/tools/lli/ChildTarget/CMakeLists.txt`
Build script for the remote helper process `lli-child-target`. It links only ORC target-process/runtime pieces (`OrcJIT`, `OrcShared`, `OrcTargetProcess`, `Support`), reflecting that this binary is a transport/executor endpoint rather than a full compiler/JIT frontend. Integration role is narrow and testable: it is the executable launched by remote MCJIT/ORC process-control flows.
