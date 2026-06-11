# Research: sources/llvm-project/llvm/unittests/Target/LoongArch/CMakeLists.txt

Source group: `group-007265-df819e1f8606`
Grouped report: `Docs/researches/groups/group-007265-df819e1f8606_research.md`

## `sources/llvm-project/llvm/unittests/Target/LoongArch/CMakeLists.txt`
Purpose: defines the LoongArch target unittest target and its link surface. Important configuration: target-private includes for source/binary `lib/Target/LoongArch`, `LLVM_LINK_COMPONENTS` covering CodeGen, MIR parsing, MC, SelectionDAG, TargetParser, and LoongArch codegen/desc/info libs, then `add_llvm_target_unittest(LoongArchTests ...)`. Integration role: wires `InstSizes.cpp` and `MCInstrAnalysisTest.cpp` into LLVM’s target test build. Risk/study note: component list shows these tests exercise both machine-code analysis and MIR-driven backend helpers, so link breakage here usually means backend API churn.
