# Research: sources/llvm-project/llvm/unittests/tools/llvm-mca/CMakeLists.txt

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-mca/CMakeLists.txt`
- Defines `LLVMMCATests`, base includes/sources, helper functions for target fragments, and default MCA link components (`MC`, `MCA`, `Passes`, `Support`, `TargetParser`).
- Pulls in `Views/SummaryView.cpp` from the tool source tree and conditionally includes only the X86 test fragment here.
- Integration role: shared build harness for llvm-mca unit tests; like exegesis, it uses parent-scope helper mutation and late deduplication.
