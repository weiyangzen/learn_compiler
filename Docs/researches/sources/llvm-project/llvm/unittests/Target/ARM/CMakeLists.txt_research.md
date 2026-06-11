# Research: sources/llvm-project/llvm/unittests/Target/ARM/CMakeLists.txt

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/ARM/CMakeLists.txt`
- Purpose: declares the ARM target-unit-test target and its backend dependencies.
- Important symbols/config: include dirs point at ARM backend source/generated output; link components include `ARMCodeGen`, desc/info, MIR parser, SelectionDAG, GlobalISel, and core codegen infrastructure.
- Dependencies/integration: `add_llvm_target_unittest(ARMTests ...)` groups machine-instr, size, and DAG tests into one binary.
- Risks/study notes: similar structure to AArch64 confirms these tests straddle MC, MIR, and DAG layers.
