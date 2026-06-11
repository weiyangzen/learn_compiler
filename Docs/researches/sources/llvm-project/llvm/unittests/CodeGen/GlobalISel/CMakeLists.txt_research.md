# Research: sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/CMakeLists.txt

Source group: `group-007232-0bcfedf41c11`
Grouped report: `Docs/researches/groups/group-007232-0bcfedf41c11_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/CMakeLists.txt`
- Purpose/config: defines the `GlobalISelTests` unittest target and its link components.
- Key configuration: `LLVM_LINK_COMPONENTS` pulls in `${LLVM_TARGETS_TO_BUILD}` plus `AsmParser`, `CodeGen`, `CodeGenTypes`, `Core`, `FileCheck`, `GlobalISel`, `MC`, `MIRParser`, `Support`, `Target`, and `TargetParser`; `add_llvm_unittest` enumerates the test sources compiled into this suite.
- Integration/risk/study notes: this file shows the test suite is intentionally cross-target and depends on MIR parsing plus FileCheck-based textual verification; when adding new tests, link failures usually point to missing component coverage here.
